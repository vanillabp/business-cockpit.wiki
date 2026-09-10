A workflow module reaches the cockpit through one dependency and a handful of configuration keys.
This page is the setup. What your business code then writes is on
[Reporting workflows and user tasks](Reporting-workflows-and-user-tasks).

1. [What has to be there already](#what-has-to-be-there-already)<br>
   The three things the cockpit adapter builds on, and why it needs each of them.
1. [The one dependency](#the-one-dependency)<br>
   Which artifact to add, per BPMS and per platform.
1. [The smallest configuration which works](#the-smallest-configuration-which-works)<br>
   Where the cockpit server is, and what it has to know about your module.
1. [REST or Kafka](#rest-or-kafka)<br>
   The two ways a report travels, and how to choose.
1. [How a module registers itself](#how-a-module-registers-itself)<br>
   What happens at startup, and what a cockpit which is down changes about it.
1. [What the cockpit asks back](#what-the-cockpit-asks-back)<br>
   The endpoints your module answers once it is registered.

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
| Process-Engine-API | `businesscockpit-process-engine-api-adapter-spring-boot` | `businesscockpit-process-engine-api-adapter-quarkus` |

All of them are published under the group `io.vanillabp.businesscockpit`. Which version to pick, and
what the half for your engine does with your models, is in that adapter's own wiki:
[Camunda 7](https://github.com/vanillabp/businesscockpit-camunda7-adapter/wiki),
[Camunda 8](https://github.com/vanillabp/businesscockpit-camunda8-adapter/wiki),
[Process-Engine-API](https://github.com/vanillabp/businesscockpit-process-engine-api-adapter/wiki).
The Camunda 8 adapter is published once per Camunda 8 minor, so its version carries the line it was
built for.

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda7-adapter-spring-boot</artifactId>
  <version>0.9.0-SNAPSHOT</version>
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
        ui-uri-type: WEBPACK_MF_REACT
        ui-uri-path: /remoteEntry.js
        i18n-languages:
          - en
          - de
        bpmn-description-language: en
```

`workflow-module-uri` is the address the cockpit reaches your module at, both for the questions it
asks and for the forms it loads. `ui-uri-type` and `ui-uri-path` say how the forms are served;
[User task forms and status sites](User-task-forms-and-status-sites) is about those two.
`i18n-languages` names the languages your titles are reported in, and `bpmn-description-language`
says which language the names in your BPMN files are written in.

A gap here ends the boot with a message naming the key which fills it, and every gap of the
application is reported in one boot rather than one at a time. A workflow module which configures
none of these keys reports nothing at all, and the log says so while the application starts. Every
key, and the four levels a value may be written at, is on [Configuration](Configuration).

## REST or Kafka

A report travels one of two ways, and exactly one of them is configured. Neither of them, or both,
ends the boot with a message naming the keys of both.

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

Version 1 let an application put its own way in place of these two, by declaring a bean of its own.
Version 2 has no such seam yet, on either platform;
[Migrating from version 1](Migrating-from-version-1) says so in more detail.

## How a module registers itself

A workflow module tells the cockpit about itself once the application is up. The registration is an
outbox entry like every other report, so a cockpit server which is down while your application
starts does not stop it from booting. The entry waits and is repeated.

The registration carries the module id, the address the module answers at, and how its user
interface is served. From that the cockpit opens a path of its own for the module and forwards
everything below it, which is how the browser loads your forms without ever talking to your
application directly.

It happens after the workflow modules are deployed rather than during the deployment. On Quarkus the
outbox store creates its table in a startup step of its own, and an entry written any earlier would
find no table. Both platforms do it at the same point, so the two behave alike.

## What the cockpit asks back

A registered module is asked questions, and it answers them on `workflow-module-uri`. The endpoints
are generated from an OpenAPI specification, so a module implements the parts it cares about and
leaves the rest.

Two of them matter to most applications. One says which groups may see this workflow module at all,
which is what the `WorkflowModuleDetailsProvider` bean answers, described on
[Reporting workflows and user tasks](Reporting-workflows-and-user-tasks). The other serves the user
interface of the module, which the cockpit's proxy forwards to.

Everything else the cockpit knows about your tasks and cases it knows because you reported it. That
is the next page.
