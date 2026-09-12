The delivered cockpit runs as it is, and sooner or later you want your own icons, your own colours,
your own access rules or a screen the delivered one does not have. Then you build an application of
your own and let it inherit the cockpit.

It is a Spring Boot application with one dependency, one base class and a handful of beans it writes
itself. The user interface is a separate question, on
[Customizing the user interface](Customizing-the-user-interface).

1. [The library and the application](#the-library-and-the-application)<br>
   Which of the two modules you depend on, and why they are two.
1. [Setting the application up](#setting-the-application-up)<br>
   The dependency, the base class, and what it brings with it.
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

And a main class extending the cockpit's:

```java
@SpringBootApplication
public class MyCockpitApplication extends io.vanillabp.cockpit.BusinessCockpitApplication {

    public static void main(final String... args) {
        SpringApplication.run(MyCockpitApplication.class, args);
    }

}
```

`BusinessCockpitApplication` has no code in it. It carries annotations, and extending it is how your
application gets them: the component scan over `io.vanillabp.cockpit`, the three configuration
property classes, and `@EnableWebSecurity`, `@EnableMethodSecurity(securedEnabled = true)`,
`@EnableAsync` and `@EnableScheduling`. `@SpringBootApplication` and the `main` method stay yours.

Those four switches apply to your whole application and not only to the cockpit. `@Secured` works on
your own beans afterwards, and your own `@Scheduled` and `@Async` methods run on the pools this sets
up. That is worth knowing before you add the base class to an application which already has
scheduling of its own.

`BusinessCockpitStandaloneApplication` of the `container` module does exactly this and nothing else,
so it is the shortest example there is.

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
