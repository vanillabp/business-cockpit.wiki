The cockpit shows your user tasks and your business cases in its lists. What a user sees after
clicking one is yours: a form for the task, a page for the case, which is also called its status
site. Your workflow module serves those, and the cockpit loads them into its own screens.

Your module builds these parts as plain ES modules and names them in one small file,
`bc-manifest.json`. The cockpit reads that file through its proxy and loads each part with
`import()` when it needs it. A form is a web component, so it can be written in React, Vue, Angular
or anything else, independent of the framework of the cockpit. How the loading works in detail, and
every rule a module has to keep, is on one page:
[Loading the parts of a workflow module](Loading-the-parts-of-a-workflow-module). This page is the
short version for the author of a workflow module, plus the parts which have nothing to do with
loading.

The easiest start is one of the cockpit frontend blueprints in
[vanillabp-blueprints](https://github.com/vanillabp-blueprints/blueprints). They build the manifest,
the entries and the web components, in React, Vue and Angular.

Up to 0.4 the cockpit loaded the parts through webpack module federation, from a `remoteEntry.js`.
From 1.0 on that way is gone, together with the React user interface which came with the cockpit.
[Releases](Releases#up-to-100) says what changed.

1. [The four parts](#the-four-parts)<br>
   What the cockpit asks for, and where the details are.
1. [The configuration](#the-configuration)<br>
   The two keys which tell the cockpit where your parts are.
1. [The form of a user task](#the-form-of-a-user-task)<br>
   What a form is handed and what it may do with it.
1. [The status site of a case](#the-status-site-of-a-case)<br>
   The same for a business case, including its user tasks.
1. [The columns of the two lists](#the-columns-of-the-two-lists)<br>
   Which columns your module contributes and what a column may say.
1. [Parts of your own](#parts-of-your-own)<br>
   Offering more than the four, for a cockpit which asks for them.
1. [When the cockpit cannot load your pages](#when-the-cockpit-cannot-load-your-pages)<br>
   Reporting work from a system which keeps its own user interface.

## The four parts

Every cockpit asks a module for four data entries. A data entry is small JavaScript without a
framework, and it exports one function:

|     Entry      |                   The function says                   |
|----------------|-------------------------------------------------------|
| `UserTaskList` | `userTaskListColumns`: the columns of a user task row |
| `WorkflowList` | `workflowListColumns`: the columns of a case row      |
| `UserTaskForm` | `userTaskForm`: which web components show a user task |
| `WorkflowPage` | `workflowPage`: which web components show a case      |

The forms and pages themselves are visual entries. A visual entry defines web components when the
browser loads it, and it may bring any framework. The function of `UserTaskForm` names the visual
entry and its web components, so the cockpit loads only the form the user opens.

You do not have to offer all four. A workflow module without a status site leaves `WorkflowPage` out
of its manifest, and the cockpit does without it.

The names of the entries and of their exports are the contract. The format of the manifest, the
names of the web components, the areas of a page and the protocol between a part and the cockpit
are described on
[Loading the parts of a workflow module](Loading-the-parts-of-a-workflow-module).

## The configuration

Your configuration says where the manifest is:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      cockpit:
        ui-uri-type: ES_MODULES
        ui-uri-path: /bc-manifest.json
```

`ui-uri-path` is a path and not an address. The cockpit hands it to its user interface as you
reported it, and the user interface puts the proxy route of your module in front of it. So the
browser asks for `/wm/taxi-ride/bc-manifest.json`, at the address of the cockpit.

`ui-uri-type` is a string, and the cockpit server does not read it. It carries the value to the user
interface, and that one decides what to do with it. VanillaBP knows no names for it. Which names
there are is agreed between your workflow modules and your cockpit user interface. `ES_MODULES`
above is the usual value for the way this page describes.

A value is still required. Write one even if your own user interface could do without it. The day
a second value turns up, an empty entry would have to mean one of the two, and nobody can decide
afterwards which one.

## The form of a user task

The form is a web component. The cockpit creates it and sets its properties:

- `userTask`: what the cockpit knows about the task, which is what your details provider reported,
  plus a few things the form can do with it: `open`, `navigateToWorkflow`, `assign`, `unassign`,
  `claim` and `unclaim`,
- `language` and `currentUser`,
- `area`, when the form fills one area of the page and not the whole page.

The cockpit sets `userTask` again when the task changed, for example after somebody claimed it.
The module kit [`@vanillabp/bc-module-kit`](https://github.com/vanillabp/business-cockpit-module-kit)
builds such a web component from three plain functions, so you write no shadow root and no protocol
by hand.

Completing the form is not the cockpit's business. Your form calls your own application's API, and
the browser reaches it under `/wm/<workflow-module-id>/...`, which the cockpit proxies. The session
cookie travels with that request, so your application knows who is filling the form in;
[Security](Security) says what your side has to do with it.

When your API completed the task, the engine says so, your adapter reports it, and the list updates
itself. You do not tell the cockpit anything.

## The status site of a case

The page of a case is a web component as well. Its property `workflow` carries what was reported
about the case, `navigateToWorkflow`, and `getUserTasks`, which fetches the tasks of this case:

```typescript
const tasks = await workflow.getUserTasks(activeOnly, limitToCurrentUsersPermissions);
```

The second argument is the `llatcup` question from [Security](Security). Pass `true` and you get the
tasks this user could work on, pass `false` and you get every task of the case. A page saying where
a case stands usually wants `false`, a page saying what the reader has to do wants `true`.

An action on the page, cancelling a case for instance, calls your own API the same way a form does.
The cockpit never cancels anything.

## The columns of the two lists

A list holds tasks and cases of several workflow modules at once, so each module says which columns
it wants. The cockpit calls the function for each row it loads, and the columns of a list are the
union over the rows loaded at the moment. So the function must be fast and must not fetch anything.

```typescript
export const userTaskListColumns: ColumnsOfUserTaskFunction = (userTask) => [
  {
    title: { en: 'Customer', de: 'Kunde' },
    path: 'details.customer.name',
    type: 'value',
    priority: 3,
    width: '10rem',
    show: true,
    sortable: true,
    filterable: true,
    resizeable: true,
  },
];
```

`path` reaches into what you reported. `details.customer.name` is the `details` map of
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks), so the column and the
provider method have to agree on the key. `path` is also what the columns of different rows are
merged by, and what the cockpit sorts by on the server.

The cockpit sorts and filters by a path below `details.` only if each part of it holds letters,
digits, `_` and `-`. So `details.order-id` is fine, while a key with a space or a `$` can be shown in
a column but not sorted or filtered by. Give such a column `sortable: false` and `filterable: false`.
The other paths a list can be sorted and filtered by are its own fields, like `title` or `dueDate`.

`title` is one text per language. `type` decides how the cockpit draws the cell: `value`, `i18n` for
a text which is itself a map of languages, `person`, `date`, `date-time` or `time`. `priority`
orders the columns, lowest first. `width` is a CSS size, and the empty string means "take the rest".
`show` may hide a column the user can switch on. `sortable` shows the sort arrows. `resizeable` lets
the user drag the column's edge. The server does not read `filterable`; the user interface does.

The cockpit draws every cell itself, from the type of the column. A module does not draw cells of its
own today.

The cockpit adds fixed columns of its own, for example the title and, for user tasks, the assignee.
A column of your module with the same `path` does not replace a fixed column.

## Parts of your own

The four are what every cockpit asks for. A module may offer more, for example a data entry `Header`
for buttons in the header of a cockpit. A cockpit which knows about such an entry asks for it, and a
cockpit which does not know it never loads it. So a module which offers it still works everywhere.

This is how a workflow module contributes something which belongs to no single case, a form
starting a new one for instance. Which further entries there are is agreed between the cockpit and
the modules of one organisation, see
[Loading the parts of a workflow module](Loading-the-parts-of-a-workflow-module#the-header-and-dialogs).

## When the cockpit cannot load your pages

Some systems have no parts to offer. Their user interface was written long before the cockpit, and
nobody is going to rebuild it. Such a system can still report its work, and the cockpit then opens
its pages instead of loading them:

```yaml
vanillabp:
  workflow-modules:
    ticket-system:
      cockpit:
        ui-uri-type: EXTERNAL
        ui-uri-path: https://tickets.example.com/open
```

The path starts with `https://`, so the user interface opens it as it is and puts no proxy route in
front of it. `EXTERNAL` is only a name here. Write the one your cockpit user interface agreed on.

Clicking a task opens that address in a window of its own, and clicking the same task again brings
the window that is already open to the front. One address serves every task here, so the user
arrives at the other system's own list and looks for the ticket there.

A details provider does better. `setUiUriPath` says where this one task is handled:

```java
@UserTaskDetailsProvider(taskDefinition = "HANDLE_TICKET")
public UserTaskDetails handleTicket(
        final Ticket ticket,
        final PrefilledUserTaskDetails details) {
    details.setUiUriPath("https://tickets.example.com/ticket/" + ticket.getNumber());
    return details;
}
```

`PrefilledWorkflowDetails` has the same method, for the page which shows the case. What it sets wins
over the configured path, and a provider which sets nothing leaves that path in place.

Two things the cockpit does not do. It does not proxy the other system, so the address has to be one
the browser can reach by itself. And it says nothing about the user, so the other system asks who is
there in its own way and the user may have to log in a second time.

What the cockpit records stays with the cockpit. Read, claimed and assigned work as they do for any
other task, and the other system hears nothing about them. The lists show the columns the cockpit
knows for every task, and a column filled with your business data needs the data entry
`UserTaskList` of a module.
