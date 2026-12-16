The delivered cockpit runs as it is, and sooner or later you want your own icons, your own colours,
your own access rules or a screen the delivered one does not have. Then you build an application of
your own and let the cockpit come along with a dependency.

It is a Spring Boot application with one dependency and a handful of beans it writes itself. The
module `container` of the cockpit is such an application, and it is the example this page points
to. The user interface is a separate question, on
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
   The user directory, the user of a request and the two security chains.
1. [What the container brings and you write yourself](#what-the-container-brings-and-you-write-yourself)<br>
   Everything `container` adds to the library, in one table.
1. [The configuration it brings itself](#the-configuration-it-brings-itself)<br>
   Why you cannot inherit the delivered one, and how to find what is missing.

## The library and the application

The Business Cockpit is two Maven modules.

`io.vanillabp.businesscockpit:business-cockpit` is the library. It holds the services, the
persistence, the GUI API, the part which takes in what workflow modules report, the notifications,
the proxy and the login token. It has no main class, no login and no user interface, and it builds
no runnable jar. This is the one you depend on.

`io.vanillabp.businesscockpit:container` is the runnable application. It adds what makes the library
start: a main class, the configuration defaults of a standalone deployment, the concrete GUI API
controllers, a user directory for the demo profile and a login. You do not depend on it. You read
it, because it is the worked example of everything you are about to write.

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

It carries no version because the cockpit's BOM names it. The BOM names the versions of the
cockpit's own artifacts and imports the VanillaBP BOM. It names no version of Spring Boot or Spring
Cloud, so your application chooses its Spring Boot itself. Take the Spring Boot 4.1 line the cockpit
is built with. Either `spring-boot-starter-parent` is the parent of your application, or your
application imports `spring-boot-dependencies` before the cockpit's BOM:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>${spring-boot.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
    <dependency>
      <groupId>io.vanillabp.businesscockpit</groupId>
      <artifactId>business-cockpit-bom</artifactId>
      <version>${business-cockpit.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Why the platform BOM comes first is explained in
[Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first)
in the VanillaBP wiki.

The version the cockpit is built with is the one of `spring-boot-dependencies` in the root
`pom.xml` of the `business-cockpit` repository. With the import, pin `spring-boot-maven-plugin` to
the same version, because a BOM gives no plugin a version. `spring-boot-starter-parent` does that for
you.

The cockpit passes requests on to the workflow modules with the Spring Cloud gateway. The library
brings it in the version the cockpit is built with, so you do not import `spring-cloud-dependencies`
for it. Import it only if your application uses Spring Cloud for something of its own, in the
release train which fits your Spring Boot.

And a main class which says nothing about the cockpit:

```java
@SpringBootApplication
public class MyCockpitApplication {

    public static void main(final String... args) {
        SpringApplication.run(MyCockpitApplication.class, args);
    }

}
```

That is the whole setup of the cockpit itself. The jar carries auto-configurations, Spring Boot reads
them because the dependency is there, and they register the services, the persistence and the GUI
API. There is nothing to extend. What you still write is the subject of the next sections: the
controllers, the users and the login.

`BusinessCockpitStandaloneApplication` of the `container` module is that class plus a default
profile for its demo setup, so it is the shortest example there is.

There used to be a base class, `io.vanillabp.cockpit.BusinessCockpitApplication`, and an application
got the cockpit by extending it. The class is still there and it is empty now, so an application
which still names it compiles and behaves as it did. Drop the `extends` when you touch the class
next; it goes away in a release after 1.0, which [Releases](Releases) says as well.

## What it switches on for your whole application

Four Spring features the cockpit is built on are not the cockpit's alone. They act on every bean of
your application. That used to be visible in your own source, because the base class was something
you wrote down, and it arrives with the dependency now. So each of them reports itself in the log on
every start, saying what it does and what to write to decide it instead.

| Annotation | What it does to your application | How to decide it yourself |
|---|---|---|
| `@EnableWebSecurity` | Spring Security builds its filter chain, and every request passes it | Write `@EnableWebSecurity` on your own class. Spring Boot adds it when nobody else does, so it is on either way |
| `@EnableMethodSecurity(securedEnabled = true)` | `@Secured` is enforced on every bean, yours included. The cockpit needs it for the BPMS API | `business-cockpit.method-security.enabled: false`, and write `@EnableMethodSecurity(securedEnabled = true)` yourself. A plain `@EnableMethodSecurity` does not count `@Secured`, and the start stops then |
| `@EnableAsync` | Every `@Async` method returns at once and runs on a task executor. The cockpit has no such method itself | `business-cockpit.async.enabled: false` |
| `@EnableScheduling` | Every `@Scheduled` method runs on Spring's scheduler, the cockpit's own scheduled work included | `business-cockpit.scheduling.enabled: false` |

Those properties exist for an application which wants to take the decision, not as a way to trim the
cockpit down. Scheduling off stops the notifications and the live updates of the user interface with
it.

`business-cockpit.method-security.enabled: false` hands method security to you, but `@Secured` has
to count anyway. Without a chain for the BPMS API, its paths fall to the GUI chain, which lets every
user who is logged in through, and `@Secured` is the only thing which keeps them to the role
`BPMS-API`. So once the application is ready, the cockpit checks that an endpoint of the BPMS API
refuses a call without a login. If it does not, the start ends with a message which shows the
annotation to write.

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
| the workflow modules | `/gui/api/v1` | Which modules this user may load parts from, without the modules which name no group |

Copy the five and narrow what they return to what your rules require. The rule the delivered ones
apply is described under [Who sees which workflow](Security#who-sees-which-workflow), and it is a
sensible default rather than a policy.

Without these controllers your application starts, the user interface loads, and both lists stay
empty. There is nothing answering them.

## The beans nobody else can write for you

Some beans have no sensible default, so the library brings none. The `container` module has its own
version of each, and that is where to copy from.

The user directory. The beans which say who a user is and which groups they are in are demo beans of
the profile `local` in `container`, and they fetch their users from the dev shell simulator. Your
application answers this from wherever your users really live. Without it, nobody can log in.
There are three beans. A `UserDirectoryService` finds users for a search, lists all users and gets
one user by id. The interface is `io.vanillabp.cockpit.support.security.usercontext.UserDirectoryService`
in the artifact `business-cockpit-spring-boot-support`, so a workflow module can use it too. Your directory can return
`UserDetailsImpl` from the same package, a plain implementation of `UserDetails`. A
`PersonAndGroupApiMapper` and a `PersonAndGroupMapper` turn users and groups into what the API
answers and what the cockpit stores.

If your users live in Keycloak or in LDAP, you need not write the `UserDirectoryService`. Set
`business-cockpit.user-directory.type` to `keycloak` or `ldap`, and the cockpit brings it, see
[Security](Security#a-user-directory-for-keycloak-or-ldap). The two mappers are still yours.

`support` holds what your cockpit and your workflow modules both need: the cockpit's SPI, the
login token and the user with `UserDetails` and `UserDetailsImpl`. A workflow module compiles with
`support` alone, see [Connecting a workflow module](Connecting-a-workflow-module#what-a-module-takes-from-support).
So you do not need a shared library of your own for these classes.

The user of a request. The cockpit asks a bean `userDetailsProvider` for the user of every request.
`container` returns a `JwtUserDetailsProvider`, which reads the user from the login token and the
groups from your `UserDirectoryService`. Without this bean the application does not start, and the
failure report shows the three lines to write. The token carries no groups, so the cockpit calls
`getUser` of your directory on every request. Let the directory cache its users if it asks a
remote system, see [Security](Security#logging-in-and-the-token).

The two security chains. The library protects neither the user interface's API nor the BPMS API, so
your application writes both chains:

* `guiHttpSecurity` logs a person in and stores the login in the cookie of the cockpit. In
  `container` this is a login by OpenID Connect, at the simulator of the repository in the profile
  `local`. With the profile `basic-auth` it is HTTP basic, and every user's password is `test`.
  Both are a demo. A deployment names its own identity provider with the Spring Boot keys
  `spring.security.oauth2.client.*`, and the chain of `container` works with it as it is.
* `bpmsApiHttpSecurity` lets the workflow modules in, which report to the BPMS API. In `container`
  this is HTTP basic for the one account `bpms-api.username` and `bpms-api.password`.

[Security](Security#putting-an-identity-provider-in-front-of-it) shows both beans and the parts every
chain has to keep. The classes are `GuiSecurityConfiguration` and `BpmsApiSecurityConfiguration` in
`container`.

If a chain is missing, the application starts anyway, and the log names the missing chain on every
start. What a request meets then depends on the other chains:

* Without any chain of your own, Spring Boot adds its default chain. It asks for a login on every
  path, with a password it generates and prints. Nobody can log in, and nothing is open.
* With chains of your own but not these two, a request which none of your chains takes is not
  checked at all. A BPMS API endpoint still answers only a caller with the authority
  `ROLE_BPMS-API`, but the user interface's API is open.

The log looks for the two names. A chain of yours which protects the same paths under another name
works just as well, and naming it like this makes the warning go away.

## What the container brings and you write yourself

Everything `container` adds to the library, and whether your application needs its own version.

| What `container` has | Where | Your application |
|---|---|---|
| A main class with `@SpringBootApplication` | `BusinessCockpitStandaloneApplication` | Writes its own, see [Setting the application up](#setting-the-application-up) |
| The five GUI API controllers | `tasklist`, `workflowlist` and `workflowmodules` below `api/v1` | Writes its own, see [The controllers you write yourself](#the-controllers-you-write-yourself) |
| The demo user directory of the profile `local` | `users/local` | Writes its own |
| The chain `guiHttpSecurity` with the login by OpenID Connect at the provider of `spring.security.oauth2.client.*`, the login by HTTP basic of the profile `basic-auth` with the password `test`, and logging out at `/logout` | `security/GuiSecurityConfiguration` | Writes its own, usually like the chain by OpenID Connect |
| The provider and the client of the profile `local`: the simulator on port 8079 | `application-local.yaml` | Names its own identity provider |
| The bean `userDetailsProvider` | `security/GuiSecurityConfiguration` | Writes its own. `JwtUserDetailsProvider` is enough for most |
| The chain `bpmsApiHttpSecurity` with HTTP basic and its one user | `security/BpmsApiSecurityConfiguration` | Writes its own |
| Who may fetch `/assets/**` and `/static/**` without a login | in `guiHttpSecurity` | Decides in its own chain. The paths are constants of the library |
| The `application*.yaml` files: write concern, virtual threads, static files, compression, the realm `BPMS-API`, the demo profile | `src/main/resources/config` | Writes its own, see the next section |
| The document a deep link gets, `application.spa-default-file: classpath:/static/index.html` | `application.yaml` | Writes it if it has a user interface. Without it an unknown path gets 404 |
| The language of a mail to a user without one of their own, `business-cockpit.default-locale: en` | `application.yaml` | Writes it if it sends mails. Without it the template without a language in its name is used |

What the library keeps, because every cockpit needs it the same way: the login token with its cookie
and its renewal, the paths every chain leaves open, the authority the BPMS API asks for, the four
Spring features of the table above, the e-mail notification and the timings of the live updates.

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
