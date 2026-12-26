A workflow module reaches the cockpit through one dependency and a handful of configuration keys.
This page is the setup. What your business code then writes is on
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks).

1. [What has to be there already](#what-has-to-be-there-already)<br>
   The three things the cockpit adapter builds on, and why it needs each of them.
1. [The one dependency](#the-one-dependency)<br>
   Which artifact to add, per BPMS and per platform.
1. [The smallest configuration which works](#the-smallest-configuration-which-works)<br>
   Where the cockpit server is, and what it has to know about your module.
1. [REST, Kafka or a way of your own](#rest-kafka-or-a-way-of-your-own)<br>
   The ways a report travels, and how to choose one.
1. [How a module registers itself](#how-a-module-registers-itself)<br>
   What happens at startup, and what a cockpit which is down changes about it.
1. [The headers a module gets from the proxy](#the-headers-a-module-gets-from-the-proxy)<br>
   Why a module gets no `X-Forwarded-*` headers by default, which value of `trusted-proxies` is
   safe, and what changes on Kubernetes.
1. [What the cockpit asks back](#what-the-cockpit-asks-back)<br>
   The endpoints your module answers once it is registered.
1. [What a module takes from `support`](#what-a-module-takes-from-support)<br>
   The artifact a module compiles with: the SPI, the cockpit's login, the user, REST clients, the
   route to an nginx of the user interface, and the login of a user in a test on Quarkus.

## What has to be there already

Your application runs on [VanillaBP](https://www.vanillabp.io) Version 2, with the BPMS adapter for
the engine your workflows run on. The cockpit adapter listens to that adapter's engine; it does not
run anything itself.

Your application has an outbox store. Every report is written into it first and sent afterwards, in
the same transaction as the workflow aggregate the report is about. That is what makes a rolled back
workflow report nothing and a cockpit server which is down lose nothing. An application whose
aggregates live in more than one store is fine: each report goes into the store of the case it
belongs to.

Your workflow module has an id, which is VanillaBP's own, and it is the id the cockpit knows it by.
An application with several workflow modules configures each of them.

## The one dependency

One artifact per BPMS and platform. It brings the neutral half of the cockpit adapter with it, and
that half brings `io.vanillabp.businesscockpit:spi-for-java`, so the annotations your business code
uses are on the classpath without a second dependency.

| BPMS | Spring Boot | Quarkus |
|---|---|---|
| Camunda 7 | `businesscockpit-camunda7-adapter-spring-boot` | `businesscockpit-camunda7-adapter-quarkus` |
| Camunda 8 | `businesscockpit-camunda8-adapter-spring-boot` | `businesscockpit-camunda8-adapter-quarkus` |
| CIB seven | `businesscockpit-cibseven-adapter-spring-boot` | `businesscockpit-cibseven-adapter-quarkus` |
| Operaton | `businesscockpit-operaton-adapter-spring-boot` | `businesscockpit-operaton-adapter-quarkus` |
| Process-Engine-API | `businesscockpit-process-engine-api-adapter-spring-boot` | `businesscockpit-process-engine-api-adapter-quarkus` |

All of them are published under the group `io.vanillabp.businesscockpit`. Which version to pick, and
what the half for your engine does with your models, is in that adapter's own wiki:
[Camunda 7](https://github.com/vanillabp/business-cockpit-camunda7-adapter/wiki),
[Camunda 8](https://github.com/vanillabp/business-cockpit-camunda8-adapter/wiki),
[CIB seven](https://github.com/vanillabp/business-cockpit-cibseven-adapter/wiki),
[Operaton](https://github.com/vanillabp/business-cockpit-operaton-adapter/wiki),
[Process-Engine-API](https://github.com/vanillabp/business-cockpit-process-engine-api-adapter/wiki).
The Camunda 8 adapter is published once per Camunda 8 minor, so its version carries the line it was
built for. The CIB seven adapter carries the CIB seven minor in its version from 1.0.1 on, for
example `1.0.1-3.0`, because it fits one minor only. The examples on this page show the release 1.0.0. Until it is out, take the snapshot of
`main` of the repository instead. In your parent POM, import the BOM of your platform first, then
`io.vanillabp:vanillabp-bom` and `business-cockpit-bom`, as
[Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first)
in the VanillaBP wiki explains.

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-spring-boot</artifactId>
  <version>1.0.0</version>
</dependency>
```

Is your workflow module a library of its own, which another application runs? Then it compiles
against [`support`](#what-a-module-takes-from-support), the artifact
`business-cockpit-spring-boot-support`, and `support` alone is enough for that. It
brings `spi-for-java` as well. The cockpit adapter is what sends the reports, so the module needs it
to run. It takes the adapter in test scope for its own tests, and the application which runs the
module adds the adapter as shown above.

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>business-cockpit-spring-boot-support</artifactId>
  <version>1.0.0</version>
</dependency>
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-spring-boot</artifactId>
  <version>1.0.0</version>
  <scope>test</scope>
</dependency>
```

## The smallest configuration which works

Two things: where the cockpit server is, and what the cockpit has to know about your workflow
module.

```yaml
vanillabp:
  cockpit:
    rest:
      base-url: http://localhost:8080
  workflow-modules:
    taxi-ride:
      cockpit:
        workflow-module-uri: http://localhost:8081/taxi-ride
        ui-uri-type: ES_MODULES
        ui-uri-path: /bc-manifest.json
        i18n-languages:
          - en
          - de
        bpmn-description-language: en
        initiator-source: by-application
```

`workflow-module-uri` is the address the cockpit reaches your module at, both for the questions it
asks and for the forms it loads. `ui-uri-type` and `ui-uri-path` say how the forms are served;
[User task forms and status sites](User-task-forms-and-status-sites) is about those two.
`i18n-languages` names the languages your titles are reported in, and `bpmn-description-language`
says which language the names in your BPMN files are written in.

`initiator-source` has no default, and a reporting module without it does not start. Write
`by-application` where your details providers set the initiator themselves, which is the usual
case, and `system` where this module knows no action a user causes. Nobody can work out later who
caused a case, so a case which ran without an initiator stays without one.
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks) says where the value comes
from and what happens when it is missing at runtime.

A module whose user interface the cockpit cannot load writes the whole address of one of its own
pages as `ui-uri-path` instead, starting with `http://` or `https://`. Such an address is opened as
it is, and opening a task takes the user there in a window of its own. `ui-uri-type` then carries
the name your cockpit user interface agreed on for such modules. Your details provider may hand out an address per task, so that the user lands on
the very ticket the task is about.

A gap here ends the boot with a message naming the key which fills it, and every gap of the
application is reported in one boot rather than one at a time. A workflow module which configures
none of these keys reports nothing at all, and the log says so while the application starts. Every
key, and the four levels a value may be written at, is on [Configuration](Configuration).

## REST, Kafka or a way of your own

A report travels the way you choose. Two ways come with the cockpit adapter, and you configure one
of them. Neither of them, or both, ends the boot with a message naming the keys of both. The third
way is one you write yourself, and it needs no key at all.

REST is the straightforward one. `vanillabp.cockpit.rest.base-url` is the address of the cockpit
server's BPMS API, and choosing that key chooses this way. The report is a POST, and the answer says
whether the cockpit took it. A cockpit which is down means a failed call, the outbox entry stays,
and it is repeated with a backoff until the server takes it. The connection is yours to describe:
basic authentication or the client credentials flow, timeouts, a proxy, a truststore.

Kafka is the other one. `vanillabp.cockpit.kafka.bootstrap-servers` names the brokers and chooses
this way, and three topics carry the three kinds of report. The adapter builds its own producer, so
anything else the producer needs goes into `vanillabp.cockpit.kafka.properties.*` and is handed to
the Kafka client unchanged. Kafka takes the cockpit out of the sending path: the broker accepts the
report and the cockpit reads it when it is up again.

Which one to take is mostly an operations question. REST is one less thing to run, and it tells you
straight away whether the cockpit understood the report. Kafka is the obvious choice where your
other services already talk over it.

Your own way is a bean of type `BusinessCockpitTransport`. Where the application has one, the
cockpit adapter reports through it and leaves both shipped transports alone. The interface has one
method per kind of report, and each of them is called while an outbox entry is dispatched. Your
transport is therefore handed a finished report, and it inherits what the dispatch does around it. A
call which fails is repeated with a backoff. The call runs in the transaction of the workflow
aggregate. Several reports about one user task have already collapsed into the one you are given.

On Spring Boot the bean is an ordinary one, and the shipped transport steps aside for it the way
version 1's publishing beans did:

```java
@Bean
public BusinessCockpitTransport ourOwnTransport() {
    return new OurOwnTransport();
}
```

On Quarkus it is a `@Singleton` class or a `@Produces` method. The adapter declares its own transport
as a bean which steps aside for any other one: CDI's `@Reserve` in the releases built on Quarkus 4, ArC's
`@DefaultBean` before. So yours wins without any qualifier.

Such an application configures neither `vanillabp.cockpit.rest.base-url` nor
`vanillabp.cockpit.kafka.bootstrap-servers`, and it starts all the same. The boot says that the
reports go through the bean you brought. Where one of the two keys is set as well, the adapter does
not read it and the boot says so, because a key nobody reads is worse than no key. Both keys next to
your own bean end the boot, since nothing then says which of the two transports you meant.

To send what a shipped transport sends and do something more with it, wrap it. Ask for the bean of
type `BusinessCockpitConfiguration` and build the shipped transport from it:

```java
@Bean
public BusinessCockpitTransport ourOwnTransport(
        final BusinessCockpitConfiguration configuration) {
    return new OurOwnTransport(BusinessCockpitAssembly.transportOf(configuration));
}
```

`BusinessCockpitTransport` is a published interface of the cockpit adapter. It is not changed
without an upgrade note, so a transport of your own is as safe to keep as the configuration keys
are.

## How a module registers itself

A workflow module tells the cockpit about itself once the application is up. The registration is an
outbox entry like every other report, so a cockpit server which is down while your application
starts does not stop it from booting. The entry waits and is repeated.

The registration carries the module id, the address the module answers at, and how its user
interface is served. From that the cockpit opens a path of its own for the module and forwards
everything below it, which is how the browser loads your forms without ever talking to your
application directly.

The path is `/wm/<workflow-module-id>/`, so the id has to be a plain segment of a path. It may
hold only letters, digits, `-`, `_`, `.` and `~`, and not only dots. `workflow-module-uri` has to
be an absolute `http` or `https` address with a host, like `http://taxi-ride:8080/taxi-ride`. The
cockpit adapter checks both when your application starts and stops it with a message which names
the value. The cockpit checks them again and refuses a registration which breaks them: over REST
with `400 Bad Request`, over Kafka by dropping it with an error in its log. Nothing of a refused
registration is stored, and the other modules keep their paths. A target of the group hierarchy
which has no value is dropped, and the hierarchy may name each group once only.

A module which an older version of the cockpit stored with such a value is passed over when the
cockpit starts, with an error in the log. The cockpit starts all the same, and the module gets its
path back once it registers again with valid values.

It happens after the workflow modules are deployed rather than during the deployment. On Quarkus the
outbox store creates its table in a startup step of its own, and an entry written any earlier would
find no table. Both platforms do it at the same point, so the two behave alike.

## The headers a module gets from the proxy

By default a module behind `/wm/<id>/` gets no `X-Forwarded-*` header. If your module does not read
these headers, and the modules and blueprints of VanillaBP do not, you can skip this section. If it
reads its id from `X-Forwarded-Prefix`, or builds links with `server.forward-headers-strategy`, set
`trusted-proxies` in the cockpit to the addresses of your ingress, and never to `.*`.

The cockpit forwards with the Spring Cloud gateway. The gateway works out these headers for every
request, and then removes them again unless a proxy is trusted. The key is
`spring.cloud.gateway.server.webmvc.trusted-proxies`. Its value is a regular expression of Java,
and it has to match the whole address the request comes from, which is the address of your ingress
when there is one:

```yaml
spring:
  cloud:
    gateway:
      server:
        webmvc:
          # the two addresses of the ingress, and nothing else
          trusted-proxies: '10\.0\.0\.5|10\.0\.0\.6'
```

Once the key has any value, every request gets the headers, from a trusted address or not. The value
only decides what happens to the headers a client sent itself. This is what a module receives. The
client sends `X-Forwarded-Prefix: /wm/another-module` in the right column:

| `trusted-proxies`                 | the client sends no such header | the client sends its own `X-Forwarded-Prefix`                      |
|-----------------------------------|---------------------------------|--------------------------------------------------------------------|
| not set                           | no `X-Forwarded-*` header       | no `X-Forwarded-*` header                                          |
| `.*`                              | `X-Forwarded-Prefix: /wm/<id>`  | `X-Forwarded-Prefix: /wm/another-module,/wm/<id>`                  |
| matches the client (your ingress) | `X-Forwarded-Prefix: /wm/<id>`  | `X-Forwarded-Prefix: /wm/another-module,/wm/<id>`                  |
| does not match the client         | `X-Forwarded-Prefix: /wm/<id>`  | `X-Forwarded-Prefix: /wm/<id>`, the value of the client is removed |

`X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Forwarded-Port`, `X-Forwarded-For` and `Forwarded`
behave the same way. A trusted client's value comes first, and the cockpit appends its own after a
comma. There is one exception: of `X-Forwarded-For`, the cockpit keeps only the addresses the
pattern trusts. So the address of the browser, which your ingress reports there, is dropped unless
the pattern matches it too.

**Do not use `.*`.** It trusts the headers of every client. Whoever reaches the cockpit directly,
past the ingress, can send `X-Forwarded-Prefix: /wm/other-module`, and your module sees this value
in front of the real one. If the module takes its id, and with it its roles, from this header, that
is a way to act as another module. `.*` is safe only when nothing but the ingress can reach the
cockpit, and the ingress replaces these headers instead of passing on what the browser sent.

Use a pattern of the addresses of your ingress instead. Make the ingress replace the
`X-Forwarded-*` headers of the browser, because a trusted value comes first. Best of all, let your
module know its id from its own configuration, and do not read it from a header at all.

Up to 0.4.x the cockpit's proxy always sent these headers. See the
[upgrade notes](https://github.com/vanillabp/business-cockpit/blob/main/UPGRADE.md#a-module-behind-the-proxy-gets-no-forwarded-headers-until-you-trust-a-proxy).

### On Kubernetes: `server.forward-headers-strategy: native`

The cockpit itself sets no `server.forward-headers-strategy`. Spring Boot sets it to `native` on its
own when it finds that it runs on Kubernetes. Then Tomcat reads `X-Forwarded-For`,
`X-Forwarded-Proto`, `X-Forwarded-Host` and `X-Forwarded-Port` before the gateway sees the request.
Tomcat changes the address of the client, the scheme, the host and the port of the request to what
these headers say. It does this for every client whose address it trusts, and by default it trusts
the loopback address and the private networks. On Kubernetes that is every pod of the cluster.
Tomcat does not read `X-Forwarded-Prefix`.

The gateway then works with the request as Tomcat changed it. This is what a module receives when
the client sends `X-Forwarded-Prefix`, `X-Forwarded-Host`, `X-Forwarded-Proto` and
`X-Forwarded-For`, and Tomcat trusts the client:

| `trusted-proxies`                 | what a module receives with `native`                                                                                                                                      |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| not set                           | no `X-Forwarded-*` header, as without `native`                                                                                                                            |
| `.*`                              | the prefix of the client comes first, as without `native`. Host and scheme carry the value of the client twice, `X-Forwarded-For` only the address the client named       |
| matches the client (your ingress) | if the ingress sends `X-Forwarded-For`: only `X-Forwarded-Prefix: /wm/<id>`, the prefix of the ingress is dropped. Host, scheme and address are those the ingress reports |
| does not match the client         | `X-Forwarded-Prefix: /wm/<id>`, as without `native`. But host, scheme, port and address are those the client claims, not those the cockpit saw                            |

Two rows need a closer look:

- **Your ingress loses its prefix.** An ingress puts the address of the browser into
  `X-Forwarded-For`. Tomcat makes that address the address of the client, so the gateway no longer
  sees the address of the ingress, and `trusted-proxies` does not match. The gateway drops the
  `X-Forwarded-Prefix` of the ingress, and the module gets only `/wm/<id>`.
- **A client past the ingress can set host, scheme and address.** The gateway drops the headers of a
  client it does not trust, as without `native`. But it builds its own values from the request,
  and Tomcat has already put the values of the client there. Only the prefix stays safe.

To close the second gap, tell Tomcat to trust only your ingress, with the same addresses as
`trusted-proxies`:

```yaml
server:
  tomcat:
    remoteip:
      internal-proxies: '10\.0\.0\.5|10\.0\.0\.6'
```

A client which reaches the cockpit directly then gets the same headers as in the table further up.
The first point stays: an ingress which sends `X-Forwarded-For` still loses its prefix. If your
module needs the prefix of the ingress, set `server.forward-headers-strategy: none`, and the table
further up holds on Kubernetes as well. The cockpit then ignores these headers itself too, for
example when it builds the address the login at the provider returns to.

**The start warns about it.** 1.0.0 says nothing, but every later release logs a warning on each start
as long as Tomcat reads these headers and trusts all private networks. Tomcat reads them in two cases:

- The strategy is `native`, whether you set it or Spring Boot chose it.
- `server.tomcat.remoteip.remote-ip-header` or `server.tomcat.remoteip.protocol-header` has a value.
  Then the strategy does not matter, not even `none`, and it happens outside of Kubernetes as well.

There are three ways out:

1. Set `internal-proxies` as shown above. This is the best way, because only your ingress is trusted
   then. If your strategy is `framework`, set it to `native` as well, because with `framework` Spring
   reads the headers itself and trusts every client.
2. Set `server.forward-headers-strategy: none`, if nobody needs these headers, and remove the two keys
   `remote-ip-header` and `protocol-header` if you have them. The cockpit then sees the address and
   the scheme the ingress calls it with. So a login at a provider may return to a wrong address, and
   behind an ingress which ends HTTPS the login cookie is secure only with
   `business-cockpit.jwt.cookie.secure: true`.
3. Tell the cockpit that you want it this way. Do this only if you do not know the addresses in
   advance, and something else lets nobody but the ingress reach the cockpit, for example a
   NetworkPolicy of Kubernetes:

   ```yaml
   business-cockpit:
     trust-forwarded-headers-of-private-networks: true
   ```

   This key changes nothing but the warning. Tomcat still trusts every private network.

`server.tomcat.remoteip.trusted-proxies` does not help here. It adds addresses Tomcat trusts and
takes none away.

Spring Boot 4.2 has a new name for `server.forward-headers-strategy`:
`server.request.header.forwarded.strategy`, with `web-server` instead of `native`. The old key still
works, but Spring Boot does not start with both. The warning names the key which fits your
application.

## What the cockpit asks back

A registered module is asked questions, and it answers them on `workflow-module-uri`. The endpoints
are generated from an OpenAPI specification, so a module implements the parts it cares about and
leaves the rest.

Two of them matter to most applications. One says which groups may see this workflow module at all,
which is what the `WorkflowModuleDetailsProvider` bean answers, described in
[Who sees which workflow module](Security#who-sees-which-workflow-module). The other serves the user
interface of the module, which the cockpit's proxy forwards to.

Everything else the cockpit knows about your tasks and cases it knows because you reported it. That
is the next page.

## What a module takes from `support`

`support` holds what the cockpit and a workflow module both need. On Spring Boot its artifact is
`io.vanillabp.businesscockpit:business-cockpit-spring-boot-support`, on Quarkus it is
`io.vanillabp.businesscockpit:business-cockpit-quarkus-support`. With `support` as its only
dependency, a workflow module compiles. So you do not need a shared library of your own for the
cockpit and your modules.

A module which serves its own pages behind the cockpit's proxy has to know who is calling. The
cockpit's login travels with every request as a cookie, and
[Reaching a workflow module](Security#reaching-a-workflow-module) says why the module checks it
itself. The classes for that are in `support` as well, and the cockpit uses them in the same way:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>business-cockpit-spring-boot-support</artifactId>
  <version>1.0.0</version>
</dependency>
```

It has six parts:

- `io.vanillabp.spi.cockpit` comes from `io.vanillabp.businesscockpit:spi-for-java`, which `support`
  depends on. It holds the annotations and types your business code reports with, see
  [Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks). VanillaBP's own SPI
  comes along with it.
- `io.vanillabp.cockpit.support.security.jwt` checks the token in the cookie.
  `PassiveJwtSecurityFilter` reads it on every request, and `JwtAuthenticationTokenMapper` turns
  it into a Spring Security authentication. The settings are a `JwtProperties`, with the same
  `hmacSHA256-base64` key the cockpit signs with. The token names the user but carries no groups,
  so the mapper takes a `UserDirectoryService` and asks it for the groups on every request. Your
  module brings one which knows the same users by the same ids as the cockpit's. Let it cache the
  users if it asks a remote system. If the bean is missing, the start fails and says which bean to
  add.
- `io.vanillabp.cockpit.support.security.usercontext` tells your code who sent the request.
  `UserContext` gives the user's id and details, and `GroupHierarchyResolver` adds the groups your
  module's group hierarchy derives from the ones the user has. `UserDetailsImpl` is a plain
  implementation of `UserDetails`, for code which builds the details of a user itself. See
  [The groups of the user](#the-groups-of-the-user) for how a module reads them.
- `io.vanillabp.cockpit.support.usertask` holds the three exceptions a form of your module needs.
  Throw `BcUnknownTaskException` when the task id of a request does not belong to the workflow,
  `BcTaskNotOpenException` when the task was completed or canceled already, for example because the
  form was sent twice, and `BcTaskClaimedByAnotherUserException` when the task is open but another
  user claimed it. `BcUserTaskExceptionHandler` answers the first two with `404 Not Found` and the
  third with `409 Conflict`, and sends the message as plain text, so the form can show it. Add it to one of your
  configurations with `@Import(BcUserTaskExceptionHandler.class)`. Nothing registers it on its own.
  The cockpit's own task list answers giving back somebody else's task with `400 Bad Request`, not
  with 409, see [Security](Security#who-sees-which-user-task).
- `io.vanillabp.cockpit.support.rest.httpservice` configures REST clients from keys. A client is an
  interface generated from the OpenAPI file of the API, and Spring turns it into a client. Use it
  to call the cockpit or any other service, see
  [REST clients on Spring Boot](#rest-clients-on-spring-boot). It sends with the JDK's own
  `HttpClient`, so `support` brings neither OpenFeign nor OkHttp.
- `io.vanillabp.cockpit.support.userinterface` passes the files of your module's user interface
  on to an nginx of its own, if the application sets the address of the nginx, see
  [The user interface from an nginx](#the-user-interface-from-an-nginx).

The module brings no MongoDB and no Kafka. Spring Web, Spring Security and Spring's JWT classes are
optional dependencies of it, so a module which checks the login adds
`spring-boot-starter-security` and `spring-security-oauth2-jose` itself. One which only uses REST
clients needs neither. A client which fetches an OAuth token needs
`spring-security-oauth2-client`, and the start says so if it is missing.

### The groups of the user

The login token of the cockpit names the user and carries no groups, on purpose. Your module still
gets them, on every request: `support` asks your `UserDirectoryService` for the user, your group
resolver adds what your group hierarchy derives, if you configured one, and the groups become the
authorities of the request. Read them from the
user of the request:

```java
final var user = userContext.getUserLoggedInDetails();
if (!user.hasAuthority("RISK_ASSESSMENT")) {
  throw new BcUnauthorizedException("Only risk assessment may decide");
}
// four eyes: the user who decides is not the user who requested
if (user.getId().equals(loanRequest.getRequestedBy())) {
  ...
}
```

`getAuthorities()` holds every group of the user and `USER_<id>`, so a list of authorities can name
single users as well as groups. On Spring Boot they are the authorities of Spring Security, and
`@PreAuthorize("hasAuthority('RISK_ASSESSMENT')")` works. On Quarkus they are the roles of the
request, and `@RolesAllowed("RISK_ASSESSMENT")` works.

So do not read groups from the token, and do not keep a second list of who is in which group next
to the directory. The directory is the one source. It has to know the same users by the same ids as
the cockpit's, so in production it asks the same system as the cockpit, for example Keycloak or
LDAP. In tests and in the dev shell a directory with fixed users is enough.

The setup of the simulator in the cockpit's repository is a working example, in
[WebSecurityConfiguration](https://github.com/vanillabp/business-cockpit/blob/main/development/simulator/src/main/java/io/vanillabp/cockpit/simulator/config/WebSecurityConfiguration.java).
It builds the directory, the filter, the mapper and the user context as beans, and it puts the
filter behind basic authentication.

### REST clients on Spring Boot

A REST client is an interface which the OpenAPI generator `spring` writes with the library
`spring-http-interface`. `@ImportHttpServices` puts it into an HTTP service group, and Spring
Framework turns it into a client. Spring Boot configures the group from keys, and `support` adds
what Spring Boot has no key for. It does that for every group of the application, so there is
nothing to switch on. The keys of a group live below a prefix your module chooses, never below
`vanillabp`:

```java
interface LoanApprovalInventory extends InventoryApi {
}

@Configuration
@ImportHttpServices(group = "loan-approval-inventory", types = LoanApprovalInventory.class)
class LoanApprovalInventoryClient {

  @Bean
  HttpServiceGroupPrefix loanApprovalInventoryKeys() {
    return HttpServiceGroupPrefix.of("loan-approval-inventory", "loan-approval.inventory");
  }

}
```

```yaml
loan-approval:
  inventory:
    base-url: https://inventory.example.com/api
    read-timeout: PT2S
```

Your module then injects `LoanApprovalInventory`. The empty sub-interface gives the module a bean
type of its own. Two modules of one application may call the same service with different keys,
for example different timeouts: each imports the generated interface into a group of its own, at
a prefix of its own. Values the two share are yours to write twice, or to bring in a library of
your own.

Timeouts, redirects, default headers and an SSL bundle are Spring Boot's own keys. A key which
holds a time takes an ISO-8601 duration only, such as `PT2S`. `support` adds a
proxy, `verify-ssl: false` for test systems, logging with bodies, retries, an OAuth token of the
client credentials grant and `connection-pool-size`. A group without `base-url`, a key nobody
reads, an incomplete proxy or an OAuth client without credentials stops the start. All problems of
all groups come in one list, and each entry names the key to set. A module which calls a service
only if the application wants it puts `@ConditionalOnHttpServiceGroupAddress(prefix = ...)` on the
class which imports the group. Without the address there is no group then, and the application
starts. An answer with an error status comes as Spring's `HttpClientErrorException` or
`HttpServerErrorException`, no answer at all as `ResourceAccessException`.

The requests go out through the JDK's own `HttpClient`, which has no limit of connections, so
`connection-pool-size` changes nothing there. If Apache HttpClient 5 is on the class path, for
example through the client of Camunda 8, Spring Boot sends with that library instead. It opens
five connections to a server at the same time and lets every further request wait.
`connection-pool-size` then sets how many connections the group opens at most, to the server and
in total. A group which sends many requests at once sets it. Together with any other HTTP library
the key stops the start, so it never looks like it works while it does nothing.

The [support README](https://github.com/vanillabp/business-cockpit/blob/main/support/README.md#http-service-clients)
lists every key. It also shows how the client module of an API brings the configuration along as
an auto-configuration, so an application only adds the dependency and sets the keys, in
[A client module brings its AutoConfiguration](https://github.com/vanillabp/business-cockpit/blob/main/support/README.md#a-client-module-brings-its-autoconfiguration).

To call the cockpit, use the generated client of the official GUI API,
`io.vanillabp.businesscockpit:official-gui-api-spring-boot-client`. Its version comes from
`business-cockpit-bom`. It brings the group `official-gui-api`, whose keys are in Spring Boot's
place:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>official-gui-api-spring-boot-client</artifactId>
</dependency>
```

```yaml
spring:
  http:
    serviceclient:
      official-gui-api:
        base-url: https://cockpit.example.com
```

`base-url` is the address of the cockpit, with its context path if it has one, for example
`https://example.com/cockpit`. It never holds `/gui/api/v1`: the client adds the path of the API
itself. So moving to a new version of the API means switching the dependency only. An address
which ends with `/gui/api/v1` stops the start, and the message shows the address to set.

Without the address there is no group and no client, and the application starts. So the
dependency asks for no key, not in a test and not in an application without a cockpit. A class
which calls the cockpit only if the address is set takes an `ObjectProvider` of the interface. A
workflow module which wants the keys below a prefix of its own imports the interfaces it needs
into a group of its own, as above:

```java
interface LoanApprovalTasklist extends OfficialTasklistApi {
}

@Configuration
@ImportHttpServices(group = "loan-approval-cockpit", types = LoanApprovalTasklist.class)
class LoanApprovalCockpitClient {

  @Bean
  HttpServiceGroupPrefix loanApprovalCockpitKeys() {
    return HttpServiceGroupPrefix.of("loan-approval-cockpit", "loan-approval.cockpit");
  }

}
```

```properties
loan-approval.cockpit.base-url=https://cockpit.example.com
```

The group of the client module then steps back, and the group of your module gets the path of the
API added as well. While your module answers a request of the cockpit's user interface, every call
of the official GUI API sends that request's cookie along, so the cockpit answers as the user.
`OfficialCurrentUserApi.currentUser(null)` tells who the user is, and
`OfficialTasklistApi.getUserTask(id, null)` whom the task is assigned to: if another user claimed
it, throw `BcTaskClaimedByAnotherUserException`. The cookie goes to the interfaces of the official
GUI API only. These clients keep no cookies of their own, because one client serves all users:
do not set `cookie-handling` for their group, the start stops if you do, and
`spring.http.clients.cookie-handling` does not apply to them. The
[README of the client](https://github.com/vanillabp/business-cockpit/blob/main/apis/official-gui-api/client/spring-boot/README.md)
has the details.

`ClientsConfigurationBase` is gone. To move a client built with it, see the section
[`ClientsConfigurationBase` is gone: REST clients are HTTP service clients](https://github.com/vanillabp/business-cockpit/blob/main/UPGRADE.md#clientsconfigurationbase-is-gone-rest-clients-are-http-service-clients)
of `UPGRADE.md`. The keys keep their meaning, and most keep their names. Callers catch Spring's
exceptions instead of Feign's.

### On Quarkus

A workflow module on Quarkus depends on `business-cockpit-quarkus-support` instead:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>business-cockpit-quarkus-support</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can leave the version out if your application imports `business-cockpit-bom` after
`quarkus-bom`. The cockpit's BOM names only the cockpit's own artifacts and the VanillaBP BOM, so the
versions Quarkus brings stay as they are. Without it, name the version yourself, as above. The order
of the BOMs is explained in [Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first).

It has the same parts as on Spring Boot, in the same packages:

- `io.vanillabp.spi.cockpit`, the same SPI as on Spring Boot.
- `UserDetails`, `UserDetailsImpl`, `UserDirectoryService` and `GroupHierarchyResolver`, the same
  classes as on Spring Boot.
- The check of the token in the cookie. You register nothing: Quarkus finds it in the jar. On every
  request it reads the cookie `bc`, checks the token with the key the cockpit signs with, and asks
  your `UserDirectoryService` for the user and the groups. The groups become the roles of the
  request, so `@RolesAllowed("CLERK")` on an endpoint works as it stands. The rules are those of
  Spring Boot: a request without the cookie, or with a token which is not valid, has no user and
  goes on. An endpoint which needs a user answers `401 Unauthorized`, one which needs a group the
  user does not have answers `403 Forbidden`. A directory which fails fails the request.
- `UserContext` in `io.vanillabp.cockpit.support.security.usercontext`, with the same methods as
  on Spring Boot. Inject it into your endpoint. A request without a user ends in
  `BcUnauthorizedException`. It tells the user of whatever login the request has, so it works with
  a login of your own as well.
- A group hierarchy goes into a bean of type `GroupResolver` of your own, for example one which
  calls `GroupHierarchyResolver`. Without it, the groups are taken as the directory gives them.
- The route to an nginx of your module's user interface, the same as on Spring Boot, see
  [The user interface from an nginx](#the-user-interface-from-an-nginx).
- The exceptions `BcUnknownTaskException`, `BcTaskNotOpenException`,
  `BcTaskClaimedByAnotherUserException` and `BcUnauthorizedException`, and the answers to them:
  `404 Not Found` for the first two, `409 Conflict` and `401 Unauthorized`, each with the message as
  plain text, so the form can show it. Unlike on Spring Boot, you register nothing. If
  your application uses Quarkus REST, the extension `quarkus-rest`, it finds the answers in the jar
  on its own. The older RESTEasy Classic, `quarkus-resteasy`, does not.

Quarkus itself is an optional dependency of `support`, so your module adds the extensions it uses:

- Only the exceptions and their answers: `quarkus-rest`.
- The check of the cockpit's login token as well: `quarkus-rest` and `quarkus-security`.
  `quarkus-rest` brings `quarkus-vertx-http`, which the check needs too.

A module without `quarkus-security` builds and starts without any key of the cockpit, and the
answers to the exceptions work. It has no check of the token then, the log says so in one line, and
`UserContext` knows nobody. If such a module sets the key the cockpit signs with anyway, it does not
start, and the message says to add `quarkus-security`.

Your module sets the key the cockpit signs with, under the same name as in the cockpit:

```properties
business-cockpit.jwt.hmacSHA256-base64=${COCKPIT_JWT_SECRET}
# only if the cockpit names its cookie differently
business-cockpit.jwt.cookie.name=bc
```

Those two are the only keys a Quarkus module reads. The application does not start if the key is
missing or too short, if it has no `UserDirectoryService`, or if a key below `business-cockpit.` is
one nobody reads. The message says what to add, or which key was probably meant. The keys which say
how the cookie is written, like `business-cockpit.jwt.cookie.secure`, belong to the cockpit alone,
because only the cockpit writes the cookie, and the message says so too.

A login of your module's own, for example HTTP basic authentication for other clients, works next
to the check of the cockpit's token. Keep the key and the directory. The check is passive, so a
request without the cookie goes on to your login, and `UserContext` tells the user of whichever
login the request has. Only a module with `quarkus-security` which does not read the cockpit's
login at all, because no request reaches it through the cockpit, leaves the check out with a build
property in its `application.properties`:

```properties
business-cockpit.jwt.enabled=false
```

#### REST clients on Quarkus

`RestClients` in `io.vanillabp.cockpit.support.rest.restclient` builds a client of Quarkus' REST
client from keys. The client is an interface the OpenAPI generator `jaxrs-spec` writes from the
API's OpenAPI file. The keys have the same names and defaults as on Spring Boot, and they live at
a prefix your module chooses, never below `vanillabp`, `quarkus` or `business-cockpit`. Produce
each client while the application starts, so a missing key stops the start and not the first call:

```java
@ApplicationScoped
public class LoanApprovalClients {

  @Produces
  @Singleton
  @Startup
  @LoanApproval
  InventoryApi inventory(
      final RestClients restClients) {
    return restClients.build(InventoryApi.class, "loan-approval.inventory");
  }

}
```

```properties
loan-approval.inventory.base-url=https://inventory.example.com/api
loan-approval.inventory.read-timeout=PT2S
```

Add the extension `quarkus-rest-client-jackson`. Timeouts, redirects, default headers, TLS, a proxy,
logging, retries and an OAuth token of the client credentials grant all come from keys at the
prefix. A configuration of the Quarkus TLS registry, named in `tls-configuration-name`, takes the
place of Spring Boot's `ssl.bundle`. Two modules of one application may call the same service with
different keys: each builds the interface at its own prefix and tells its bean apart by a qualifier
of its own, like `@LoanApproval` above. `connection-pool-size` sets how many connections the
clients at a prefix open at most at the same time. Without it they open up to 50, the default of
Quarkus, and further requests wait. A key nobody reads, a missing address, an incomplete proxy
or an OAuth client without credentials stops the start, and the message names the key. The
[support README](https://github.com/vanillabp/business-cockpit/blob/main/support/README.md#rest-clients-on-quarkus)
lists every key.

To call the cockpit, use the generated client of the official GUI API,
`io.vanillabp.businesscockpit:official-gui-api-quarkus-client`, in the same version:

```properties
loan-approval.cockpit.base-url=https://cockpit.example.com
```

```java
@Produces
@Singleton
@Startup
@LoanApproval
OfficialTasklistApi tasklist(
    final RestClients restClients) {
  return restClients.build(OfficialTasklistApi.class, "loan-approval.cockpit");
}
```

`base-url` is the address of the cockpit, with its context path if it has one. It never holds
`/gui/api/v1`: the client adds the path of the API itself, as on Spring Boot, and an address which
ends with it stops the start. While your module answers a
request of the cockpit's user interface, every call of the official GUI API sends that request's
cookie along, so the cockpit answers as the user. `OfficialCurrentUserApi.currentUser(null)` tells
who the user is, and `OfficialTasklistApi.getUserTask(id, null)` whom the task is assigned to: if
another user claimed it, throw `BcTaskClaimedByAnotherUserException`. The cookie goes to the
interfaces of the official GUI API only, never to the client of another service. The
[README of the client](https://github.com/vanillabp/business-cockpit/blob/main/apis/official-gui-api/client/quarkus/README.md)
has the details.

#### Logging a user in for a test on Quarkus

A test of your module which calls its beans as different users, one after the other, logs each one
in with `TestLogin` of `io.vanillabp.businesscockpit:business-cockpit-quarkus-support-test`. Add it
in test scope, in the same version as `business-cockpit-quarkus-support`:

```java
@QuarkusTest
class RiskAssessmentTest {

  @Inject
  TestLogin login;

  @AfterEach
  void logOut() {
    login.logOut();
  }

  @Test
  void onlyAnAssessorAssessesTheRisk() {
    login.logIn("bob", "LOAN_APPROVAL_ASSESS_RISK");
    // calls of the module as bob
    login.logIn("mallory");
    // calls of the module as mallory, who has no role
  }

}
```

`TestIdentityAssociation` of `quarkus-test-security` alone is not enough if your module has
permission checkers (`@PermissionChecker`). Quarkus adds them to the user of a login through its
`SecurityIdentityAugmentor` beans, and `TestIdentityAssociation` does not run those, so every check
of a permission refuses the call. `TestLogin` runs them as a login does. The roles are the ones the
test names. The user holds for the whole application until the next `logIn` or `logOut`, so log
out after each test.

The tests of the Quarkus module in the cockpit's repository are a working example, in
[support/quarkus-it](https://github.com/vanillabp/business-cockpit/tree/main/support/quarkus-it).
They have a form endpoint, a directory and a group hierarchy. Next to them,
[support/quarkus-it-without-security](https://github.com/vanillabp/business-cockpit/tree/main/support/quarkus-it-without-security)
is a module without `quarkus-security`.

### The user interface from an nginx

The cockpit loads your module's user interface from `/wm/<id>/bc-manifest.json` and forwards that to
`/<id>/bc-manifest.json` of your application, and the same for every file the manifest names.
Usually those files are in the UI jar, a dependency of the application, and Spring Boot or Quarkus
serves them. If the user interface runs in an nginx of its own instead, with a release cycle of its
own, the application passes those requests on. `support` brings the route for it on both platforms.
Your module needs no class and no key for it. The application sets the address of the nginx, below
the id of the module:

```properties
loan-approval.user-interface.address=http://nginx:8080
```

Only the scheme, the host and the port count. The path of a request stays as it is, so the nginx
serves the files below `/<id>/` as well. The route takes every GET below `/<id>/`, except your API
below `/<id>/api/`, and it runs behind the security of the application. With the address, the nginx
answers even if the UI jar is there too. Without it, there is no route.

The application adds the library which passes the requests on:

- On Spring Boot `org.springframework.cloud:spring-cloud-starter-gateway-server-webmvc`, with the
  BOM `org.springframework.cloud:spring-cloud-dependencies`. Spring Cloud Gateway sets
  `spring.http.clients.redirects` to `dont-follow` unless your application sets it. The REST
  clients of `support` are not affected: they follow redirects unless their own `redirects` key
  says otherwise. Other clients your application builds itself get the default of the gateway.
- On Quarkus `io.vertx:vertx-http-proxy`. The Quarkus BOM names its version.

The application does not start, and the message names the key, if the address has a path or is no
address, if a key `<id>.user-interface.address` names a module the application does not have, or if
the library is missing. The
[support README](https://github.com/vanillabp/business-cockpit/blob/main/support/README.md#the-user-interface-from-an-nginx)
has the details.
