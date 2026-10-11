The delivered cockpit runs as it is, and sooner or later you want your own icons, your own colours,
your own access rules or a screen the delivered one does not have. Then you build an application of
your own and let the cockpit come along with a dependency.

It is a Spring Boot application with one dependency and a handful of beans it writes itself. The
user interface is a separate question, on
[Customizing the user interface](Customizing-the-user-interface).

1. [The library and the application](#the-library-and-the-application)<br>
   Which of the two modules you depend on, and why they are two.
1. [Setting the application up](#setting-the-application-up)<br>
   The dependency, and the class you write next to it.
1. [What it switches on for your whole application](#what-it-switches-on-for-your-whole-application)<br>
   Four Spring features which are not the cockpit's alone, and how to take them over.
1. [The controllers you write yourself](#the-controllers-you-write-yourself)<br>
   The five which decide who sees what, and what happens without them.
1. [The beans nobody else can write for you](#the-beans-nobody-else-can-write-for-you)<br>
   The user directory and the security chain.
1. [The configuration it brings itself](#the-configuration-it-brings-itself)<br>
   Why you cannot inherit the delivered one, and how to find what is missing.

## The library and the application

The Business Cockpit is two Maven modules.

`io.vanillabp.businesscockpit:business-cockpit` is the library. It holds the services, the
persistence, the GUI API, the places security is hooked into, the part which takes in what workflow
modules report, the notifications, the proxy and the React application. It has no main class and
builds no runnable jar. This is the one you depend on.

`io.vanillabp.businesscockpit:container` is the runnable application. It adds what makes the library
start: a main class, the configuration defaults of a standalone deployment, the concrete GUI API
controllers, and a user directory for the demo profile. You do not depend on it. You read it,
because it is the worked example of everything you are about to write.

They used to be one jar which was both at once, and depending on it for the functionality dragged a
second application's main class and configuration files along. That is why they are two.

## Setting the application up

One dependency:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>business-cockpit</artifactId>
</dependency>
```

And a main class which says nothing about the cockpit:

```java
@SpringBootApplication
public class MyCockpitApplication {

    public static void main(final String... args) {
        SpringApplication.run(MyCockpitApplication.class, args);
    }

}
```

That is the whole setup. The jar carries auto-configurations, Spring Boot reads them because the
dependency is there, and they register the services, the persistence, the GUI API and the security
chains. There is nothing to extend and nothing to remember.

`BusinessCockpitStandaloneApplication` of the `container` module is that class plus a default
profile for its demo setup, so it is the shortest example there is.

There used to be a base class, `io.vanillabp.cockpit.BusinessCockpitApplication`, and an application
got the cockpit by extending it. The class is still there and it is empty now, so an application
which still names it compiles and behaves as it did. Drop the `extends` when you touch the class
next; it goes away with 1.0, which [Releases](Releases) says as well.

## What it switches on for your whole application

Four Spring features the cockpit is built on are not the cockpit's alone. They act on every bean of
your application. That used to be visible in your own source, because the base class was something
you wrote down, and it arrives with the dependency now. So each of them reports itself in the log on
every start, saying what it does and what to write to decide it instead.

| Annotation | What it does to your application | How to decide it yourself |
|---|---|---|
| `@EnableWebSecurity` | Spring Security builds its filter chain, and every request passes it | Write `@EnableWebSecurity` on your own class. Spring Boot adds it when nobody else does, so it is on either way |
| `@EnableMethodSecurity(securedEnabled = true)` | `@Secured` is enforced on every bean, yours included. The cockpit needs it for the BPMS API | `business-cockpit.method-security.enabled: false`, and write `@EnableMethodSecurity` yourself |
| `@EnableAsync` | Every `@Async` method returns at once and runs on a task executor. The cockpit has no such method itself | `business-cockpit.async.enabled: false` |
| `@EnableScheduling` | Every `@Scheduled` method runs on Spring's scheduler, the cockpit's own scheduled work included | `business-cockpit.scheduling.enabled: false` |

Those properties exist for an application which wants to take the decision, not as a way to trim the
cockpit down. Method security off leaves the BPMS API with what its own security chain protects, and
scheduling off stops the notifications and the live updates of the user interface with it.

## The controllers you write yourself

The library shapes the answers of the user interface's API and leaves open which tasks, cases and
modules go into them. Three abstract classes hold the shape:

* `AbstractUserTaskListGuiApiController`
* `AbstractWorkflowListGuiApiController`
* `AbstractWorkflowModulesGuiApiController`

Each of them asks its subclass one question, and that question is who may see what. A controller of
yours answers it with a visibility and is done:

```java
@RestController
@RequestMapping(path = "/gui/api/v1")
public class TasklistController extends AbstractUserTaskListGuiApiController {

    @Override
    protected UserTaskVisibility userTasksVisibleTo(
            final UserDetails currentUser) {

        return UserTaskVisibility.everythingTheUserMayWorkOn(currentUser);

    }

}
```

The visibility reaches the list, the search, the page of a single task and every action on one, so
the answer is given once and holds everywhere. `UserTaskVisibility`, `WorkflowVisibility` and
`WorkflowModuleVisibility` each name the ready-made views the cockpit ships with, and each of them
can be built by hand where none of those fits.

The delivered application answers five times, and each answer is a controller of a few lines:

| Controller | Path | What it answers |
|---|---|---|
| the task list | `/gui/api/v1` | The main list: assigned to me, mine as a candidate, my groups' tasks, and unaddressed ones |
| the current user's tasks | `/gui/api/v1/current-user` | Only what is mine personally |
| the tasks of my roles | `/gui/api/v1/user-roles` | What my groups may take and nobody assigned to me |
| the workflow list | `/gui/api/v1` | The business cases, one case, the search, and the tasks of a case |
| the workflow modules | `/gui/api/v1` | Which modules this user may load parts from |

Copy the five and narrow what they return to what your rules require. The rule the delivered ones
apply is described under [Who sees which workflow](Security#who-sees-which-workflow), and it is a
sensible default rather than a policy.

Without these controllers your application starts, the user interface loads, and both lists stay
empty. There is nothing answering them.

## The beans nobody else can write for you

Two more things live in the `container` module rather than in the library, because there is no
sensible default for them.

The user directory. The beans which say who a user is and which groups they are in are demo beans of
the profile `local`, and they fetch their users from the dev shell simulator. Your application
answers this from wherever your users really live. Without it, nobody can log in.

The security chain. The library's own chain asks for basic authentication and steps aside for a bean
named `guiHttpSecurity`. Replacing it is how an identity provider gets in front of the cockpit, and
[Security](Security) shows the bean with the parts which have to stay.

## The configuration it brings itself

The `application*.yaml` files of the `container` module are the defaults a standalone demo wants,
not the ones your deployment wants, and they are not on your classpath anyway. Your application
writes its own.

Which values yours still owes is something the application tells you while it starts. A value it
cannot run without ends the start, and that one message lists every missing property with an example
of what to write there. Everything else is a warning saying which feature stays switched off until
it is configured. So the shortest way to a complete configuration is to start the application and
follow what it prints, and [Configuration](Configuration) is the reference next to it.

One default goes unreported, because the application runs either way. Set
`spring.threads.virtual.enabled: true` yourself. The delivered application sets it in its own
`application.yaml`, which your application does not inherit, and without it every open live-update
stream and every proxied request holds a platform thread.

The write concern comes out of that same file, so write `mongodb.write-concern: majority` yourself
as well. If you write nothing there, the cockpit counts a write as stored once the primary has it,
and it warns about that on every start. [The write concern](Running-the-Business-Cockpit#the-write-concern)
says what that can cost you.
