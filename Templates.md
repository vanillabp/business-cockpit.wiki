The cockpit shows a title for every user task and every business case, and a text the search box
looks into. You can set those in your details provider, and then you write one string per language
in Java. Templates are the other way: a file per text, rendered from the aggregate, kept out of the
code.

If you set no title at all and your workflow module ships no templates, the cockpit shows the name
from the BPMN file. That works, and for a while it is enough.

1. [Switching templates on](#switching-templates-on)<br>
   The directory a module keeps its templates in, and the key which names another one.
1. [The five templates](#the-five-templates)<br>
   Which file renders which text.
1. [Where a template is looked for](#where-a-template-is-looked-for)<br>
   The three directories below the module's own, most specific first, and what `template-path`
   changes about them.
1. [Languages](#languages)<br>
   How one template serves several, and what happens without templates.
1. [What a template is handed](#what-a-template-is-handed)<br>
   The template context, the one dependency a date needs, and a test for missing values.
1. [Naming a template from your code](#naming-a-template-from-your-code)<br>
   Setting a value which is read as a template name.

## Switching templates on

Two things: [Freemarker](https://freemarker.apache.org/) on the classpath, and the templates in the
directory `<workflow-module-id>/business-cockpit-templates` of the workflow module:

```
src/main/resources/
  loan-approval/
    business-cockpit-templates/
      workflow-title.ftl
      task-fulltext-search.ftl
      LoanApproval/
        assessRisk/
          task-title.ftl
    loan-approval.bpmn
```

Nothing has to be configured. A workflow module brings everything it needs, and it relies on nothing
the application configures. So it keeps all of its resources in a directory named after itself,
the templates included, and an application with several modules gets no clash between them.

A module which keeps its templates somewhere else says so in its own configuration:

```yaml
vanillabp:
  workflow-modules:
    loan-approval:
      cockpit:
        template-loader-path: file:/etc/loan-approval/cockpit-templates
```

The value says where the directory is. `classpath:loan-templates` reads the templates from the
workflow module itself, `file:/etc/loan-approval/cockpit-templates` from the file system.
`classpath*:` is accepted as well and loads the same templates as `classpath:`, because Freemarker
asks the class loader per template and that searches every jar anyway.

A value without one of those prefixes ends the boot. Version 1 read a path without a prefix as a
directory of the file system, and the cockpit server read the same kind of value as a classpath
location, so one text meant two things depending on which side of the cockpit you wrote it on. Now
neither side guesses. The message repeats your value with both prefixes in front of it, so an
application which upgrades copies the one it meant.

A directory of the file system which cannot be read ends the boot as well, with a message naming the
key, rather than showing up as a missing title once the first task arrives. A module without the
default directory is no mistake: it has no templates, and the cockpit shows the BPMN names.

### The directory of the application

`vanillabp.cockpit.template-loader-path` names one directory for the whole application, as version 1
did. Below it every module has a directory named after its id, or after its `template-path`:

```yaml
vanillabp:
  cockpit:
    template-loader-path: classpath:cockpit-templates
```

It still works, for every module which does not name a directory of its own. Where it is set, the
default directory `<workflow-module-id>/business-cockpit-templates` is not looked at. A module which
moves its templates into the default directory therefore needs the key removed from the
application, or a `template-loader-path` of its own.

## The five templates

| File | What it renders |
|---|---|
| `workflow-title.ftl` | The title of a business case, in the list of cases and above its status site |
| `task-title.ftl` | The title of one user task |
| `task-definition-title.ftl` | The name of the kind of task, which is what a list groups and filters by |
| `task-fulltext-search.ftl` | The text the search box matches a user task against |
| `workflow-fulltext-search.ftl` | The same for a business case |

None of them has to exist. A text with no template and no value from your code falls back to the
BPMN name, and the two search texts simply stay empty.

## Where a template is looked for

Three directories below the module's own are tried, most specific first, and the first file found
wins:

```
<module directory>/<bpmn-process-id>/<task-definition>/task-title.ftl
<module directory>/<bpmn-process-id>/task-title.ftl
<module directory>/task-title.ftl
```

The module directory is `<workflow-module-id>/business-cockpit-templates`, or the directory the
module names. The other two segments are the id of that level: the BPMN process id and the task
definition. A template put directly into the module directory serves every process of the module.
That is where the templates belong which are about no single task: `workflow-title.ftl`,
`workflow-fulltext-search.ftl`, and a `task-fulltext-search.ftl` which is the same for every task.
A more specific one, further down, still wins where it exists.

`template-path` renames a segment. It may be given for one workflow and for one user task, which is
how two processes share one directory of templates. Given for the module, it renames the module's
directory below the directory of the application, and it means nothing without that key:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      cockpit:
        template-path: rides
      workflows:
        TaxiRide:
          cockpit:
            template-path: taxi
          user-tasks:
            approve:
              cockpit:
                template-path: approval
```

With that and `vanillabp.cockpit.template-loader-path`, `task-title.ftl` for the task `approve` of
`TaxiRide` is looked for in `rides/taxi/approval`, then in `rides/taxi`, then in `rides`, all below
the directory of the application. With the default directory instead, it is looked for in
`taxi-ride/business-cockpit-templates/taxi/approval`, then in `.../taxi`, then in the module
directory itself.

## Languages

A title is reported once per language named in `i18n-languages`. For each of them the same template
name is asked for with that language as the locale, so Freemarker picks `task-title_de.ftl` where it
exists and `task-title.ftl` otherwise. One file therefore serves every language until you need a
second one, and then you add it next to the first.

The two search texts are rendered once, in the first language of the list. Search matches text a
user typed, not a text a user reads, so a second copy of it in another language would only make the
index bigger.

A search template is handed the rendered titles as well, so it can join them instead of building
them again. `task-fulltext-search.ftl` gets `taskTitle`, `taskDefinitionTitle` and `workflowTitle`,
and `workflow-fulltext-search.ftl` gets `workflowTitle`. Each of them holds the titles of all
languages, by language. `taskLanguages` and `workflowLanguages` list the languages of
`i18n-languages`.

Without templates the cockpit reports the names written in the BPMN files. Those names exist in one
language, and `bpmn-description-language` says which. That is why the key is mandatory for a module
without templates and optional for one with them.

## What a template is handed

Whatever your details provider passed to `setTemplateContext`:

```java
@UserTaskDetailsProvider
public UserTaskDetails retrievePayment(
        final Ride ride,
        final PrefilledUserTaskDetails details) {
    details.setTemplateContext(Map.of("customer", ride.getCustomerName()));
    return details;
}
```

```
Retrieve payment for ${customer}
```

A map, a plain object or a record all work. A record works because the object wrapper is configured
to expose its accessors, and a record is usually the right shape for the small view object a title
needs.

A `java.time` value is the one thing which needs help. Put
`no.api.freemarker:freemarker-java8` on the classpath and a template can read a `LocalDate` or an
`OffsetDateTime`; without it a template touching one fails and says so in the log. Version 1
required that library from everybody. Here it is your choice, because most titles are text.

A user task renders all of its texts with its own template context, and that includes the title of
its workflow. So `workflow-title.ftl` reads the template context of every user task as well, and
each task needs the values it reads. This is the mistake which happens most.

A template which fails to render leaves the text as it was and writes the reason to the log. It does
not stop the report. For a value the template context does not have, the log names the template,
the value and the task:

```
The template 'classpath:loan-approval/business-cockpit-templates/workflow-title.ftl' for the user
task 'assessRisk' of the workflow 'LoanApproval' in the workflow module 'loan-approval' reads
'loan.number', which its template context does not have. ...
```

The cockpit adapter cannot check this when the application starts. The template context is an
object your details provider builds for each report, so only a test which builds one knows it.
Check it in a test of your workflow module with `TemplateContextCheck`, which comes with the cockpit
adapter. It renders the templates the way the adapter does and fails with the same messages:

```java
TemplateContextCheck
    .ofWorkflowModule("loan-approval", "en", "de")
    .assertUserTask("LoanApproval", "assessRisk", Map.of("loan", aLoan()));
```

Name the languages of `i18n-languages`, and build the template context the way your details
provider does, best by calling the same method. `assertWorkflow` checks the templates of a workflow.
A module which keeps its templates elsewhere or renames a segment says so with
`withTemplateLoaderPath`, `withTemplatePathOfWorkflow` and `withTemplatePathOfUserTask`.

## Naming a template from your code

A value you set is first treated as the name of a template:

```java
details.setTitle(Map.of("en", "payment-reminder.ftl"));
```

If `payment-reminder.ftl` exists in one of the three directories, it is rendered and the result
becomes the title. If no template of that name exists, the value stays what it is and becomes the
title itself. So a fixed title for one task needs no file at all, and a special template for one
task needs no configuration.

**Do not set a title from user input unchanged.** The value is looked up as a template name first,
whatever it holds. If a user enters a text which is the name of one of your templates, that
template is rendered instead, with the data of the aggregate, and its result becomes the title.
Put the input of a user into the aggregate instead, and write it into the title with a template.
A template treats it as data and never as the name of another template.
