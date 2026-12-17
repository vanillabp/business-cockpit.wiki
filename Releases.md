The Business Cockpit has two kinds of user, and a release note has to answer both. An application
which derives from the cockpit cares about Spring Boot, Java and the shape of what it overrides.
A workflow module which reports to a cockpit cares about which VanillaBP it runs on.

The short version: the cockpit goes 1.0 together with VanillaBP 2.0, and everything below 1.0 is a
step on the way there.

1. [The lines](#the-lines)<br>
   Which version brings what, and why 1.0 follows 0.4.
1. [Which cockpit goes with which VanillaBP](#which-cockpit-goes-with-which-vanillabp)<br>
   The one table a workflow module needs.
1. [What each step asks of you](#what-each-step-asks-of-you)<br>
   The work per upgrade, for a derived application and for a workflow module.

## The lines

| Version | What it brings |
|---|---|
| up to 0.3.x | Spring Boot 3, Java 17, a reactive backend |
| 0.4.x | Spring Boot 4.1 and Java 21, still reactive. 0.4.3 is the last release before 1.0 |
| 1.0 | VanillaBP 2, released together with VanillaBP 2.0. The backend is blocking: Spring MVC on virtual threads. The cockpit is split into a library and a container. The version 1 adapters are removed, and the cockpit adapters move to a repository per BPMS |

1.0 follows 0.4 directly. 0.8.0 was planned as the first release on Spring MVC and never came out,
so its changes arrive with 1.0. The numbers in between stay free for the reactive line, in case an
application which is not ready to move needs a fix. So a version in that range is a source of the
upgrade to 1.0, never a target.

## Which cockpit goes with which VanillaBP

| Your workflow module runs on | Use the cockpit adapters of |
|---|---|
| VanillaBP 1 | The version 1 adapters of the cockpit repository, up to and including 0.4.x |
| VanillaBP 2 | The cockpit adapter repositories (Camunda 7, Camunda 8, Operaton, CIB seven, Process-Engine-API), from 1.0 on |

The cockpit server itself is looser than that table suggests. What a workflow module reports travels
over the REST or Kafka interfaces, and those keep their OpenAPI contracts across these versions, so
a cockpit and a workflow module do not have to be upgraded on the same day.

The one artifact which does tie the two together is the Camunda 8 cockpit adapter. It is published
once per Camunda 8 minor, the same way VanillaBP's own Camunda 8 adapter is, because the client a
build was compiled against is the lowest cluster version that build accepts. Its versions therefore
carry the line, for example `1.0.0-8.9`.

The CIB seven cockpit adapter carries a line in its version too, from 1.0.1 on: the CIB seven minor
of the VanillaBP CIB seven adapter it is built for. `1.0.1-3.0` is version 1.0.1 for CIB seven 3.0.
It uses engine classes which CIB seven may change in any minor, so it fits one minor only. Unlike
the Camunda 8 adapter it has one line, which follows the minor of the CIB seven adapter. 1.0.0 was
released before the suffix and is for CIB seven 3.0. Its
[wiki](https://github.com/vanillabp/business-cockpit-cibseven-adapter/wiki#supported-cib-seven-version)
lists which version goes with which adapter.

## What each step asks of you

### Up to 0.4.0

Spring Boot 4.1 and Java 21. An application on 0.3.x or earlier carries that upgrade before anything
else, and the cockpit is the smaller half of it.

### Up to 1.0.0

1.0.0 is the next release after 0.4.3, and it carries two big steps. The blocking backend is the big
one for a derived cockpit application, and nothing at all for a workflow module. VanillaBP 2 is the
big one for a workflow module, and small for a derived cockpit.

#### The blocking backend

The backend was reactive and is now blocking. What survives is everything which is not a signature:
the MongoDB data is untouched, no collection is renamed, the REST contracts keep their
specifications, and the beans an application replaces keep their names, so whatever your
application overrides today it still overrides afterwards.

What changes is the type of nearly everything crossing those beans. No `Mono`, no `Flux`,
no `ServerWebExchange`, no `ReactiveMongoTemplate`, no `SecurityWebFilterChain`. One set of public
constants is renamed as well, the request matchers of `WebSecurityConfiguration`, and that one
breaks a derived security chain at compile time.

The second change is the split: `container` used to be both the library and the
application, and a derived application now depends on `business-cockpit` instead.
[Building a custom Business Cockpit](Building-a-custom-Business-Cockpit) describes what that means.

The split takes one thing away quietly. The five concrete controllers of the lists stayed in
`container`. An application which relied on them starts, and its lists stay empty. The abstract
controllers changed as well: a subclass answers one question, who may see what, with a visibility.
The old hooks for each read and each action are gone.
[The controllers you write yourself](Building-a-custom-Business-Cockpit#the-controllers-you-write-yourself)
shows the five, and the file `UPGRADE.md` of the repository lists every change from 0.4.x on.

There is a skill for this upgrade, `business-cockpit-upgrade-to-blocking` in the
[skills repository](https://github.com/vanillabp/skills). It surveys an application first and
reports what it found before it changes anything, which is the useful part: the compiler finds the
reactive code too, but one file at a time.

#### VanillaBP 2

The version 1 adapters are gone from the cockpit repository, and a workflow module moves to the
cockpit adapter of its BPMS, in that BPMS' own repository.
[Migrating from version 1](Migrating-from-version-1) is that step, and it happens together with the
move from VanillaBP 1 to VanillaBP 2.

For a derived cockpit there are three things. The first can wait. `BusinessCockpitApplication` is
deprecated: the cockpit now arrives through auto-configuration, so there is nothing left to extend.
The class is empty. It stays in 1.0 and goes away in a release after 1.0, so an application which
still extends it compiles and behaves as before. Drop the `extends` and you are done, see
[Building a custom Business Cockpit](Building-a-custom-Business-Cockpit#setting-the-application-up).
The same page lists the four Spring annotations which the cockpit now switches on for your whole
application from the auto-configuration, each of which says so in the log on every start.

The second is the user interface. The jars of 1.0.0 carry none, neither
`io.vanillabp.businesscockpit:business-cockpit` nor the runnable `container`, and no npm package of
the cockpit is released with 1.0.0. The cockpit repository holds no user interface any more, and
the sources of the old one are in its Git history. A derived cockpit which relied on the delivered
interface now serves none, and a path no API knows gets 404. A cockpit which brings its own
interface names its `index.html` with `application.spa-default-file`, and it is served as before.
The library has no value for that key any more. The same goes for `business-cockpit.default-locale`,
which was German. The delivered application sets English.

The third is the login. The library brings none any more: the chains `guiHttpSecurity` and
`bpmsApiHttpSecurity`, the demo users with the password `test` and the bean `userDetailsProvider`
moved into `container`. A derived cockpit which relied on them writes these beans itself.
[Building a custom Business Cockpit](Building-a-custom-Business-Cockpit#the-beans-nobody-else-can-write-for-you)
says what happens without them, and [Security](Security#putting-an-identity-provider-in-front-of-it)
shows them. `container` itself logs a person in by OpenID Connect now, at the simulator of the
repository in the profile `local`, and the profile `basic-auth` keeps the login by user name and
password. The token stays the cockpit's own JWT in the cookie.

One configuration change in this release stops a cockpit from booting, and it is worth checking
before you deploy. A template directory now says where it is, with `classpath:` or `file:` in front
of it. That holds for `business-cockpit.notification.templates.<medium>` in the cockpit and for
`vanillabp.cockpit.template-loader-path` in a workflow module. A value which was valid before and
carries no prefix ends the boot, and the message repeats it with both prefixes so the fix is one line
long. The gain is the other half: the notification templates may now come from a directory of the
file system, so an operator changes the wording of a mail without a new build.
[Configuration](Configuration#titles-live-updates-and-e-mails) has both keys.

What is still open before it is written down where it belongs: a written description of what a cockpit
user interface has to do, described under
[Customizing the user interface](Customizing-the-user-interface).

The seam letting a workflow module bring its own way of reporting is no longer among them. A bean of
type `BusinessCockpitTransport` takes the place of REST and Kafka, which
[Connecting a workflow module](Connecting-a-workflow-module#rest-kafka-or-a-way-of-your-own)
describes.
