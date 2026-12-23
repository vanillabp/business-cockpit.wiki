The Business Cockpit is published as a runnable jar. You need a MongoDB behind it and a handful of
configuration values, and the application itself tells you which ones are still missing.

This page is about running the delivered cockpit as it is. Taking the cockpit as a dependency of an
application of your own is [Building a custom Business Cockpit](Building-a-custom-Business-Cockpit).

1. [What you need](#what-you-need)<br>
   The jar, the database, and the user directory the demo profile expects.
1. [MongoDB](#mongodb)<br>
   Why it has to be a replica set, and how to get one locally.
1. [The write concern](#the-write-concern)<br>
   Which value survives a failover of the primary, and what the warning on every start is about.
1. [Starting it](#starting-it)<br>
   The two commands, and where the user interface is.
1. [What the first start tells you](#what-the-first-start-tells-you)<br>
   The values which end the start, and the ones which only switch a feature off.
1. [Letting workflow modules report](#letting-workflow-modules-report)<br>
   The one account a workflow module needs to reach the cockpit.
1. [Filling it with something](#filling-it-with-something)<br>
   Two ways to get rows into the empty lists.

## What you need

The runnable jar is the artifact `io.vanillabp.businesscockpit:container`, from
[Maven Central](https://central.sonatype.com/artifact/io.vanillabp.businesscockpit/container) or as
a snapshot from the snapshot repository of Maven Central,
`https://central.sonatype.com/repository/maven-snapshots/`. Rename it to something short, `bc.jar`
for instance.

A MongoDB, described below.

Java 21.

And, for the demo profile `local`, the simulator of the repository. That profile has no users of
its own: it loads them at startup from `http://localhost:8079/dev-shell/user/all`, and a start which
cannot reach that address fails. The simulator answers there, and it is also the OpenID Connect
provider a person logs in at. The
[dev shell simulator](Developing-UI-components-locally#the-dev-shell-simulator) serves the users as
well, but it is no provider, see [Without the simulator](#without-the-simulator). A real deployment
has its own identity provider instead, which [Security](Security) describes.

## MongoDB

MongoDB has to run as a replica set. The cockpit reads MongoDB's change stream to update a list
while somebody is looking at it, and MongoDB offers change streams on a replica set only. A single
member is a replica set too, so this is not about running three servers.

For a local setup take the compose file of the repository:

```sh
cd development
docker-compose up -d business-cockpit-mongo-setup
```

It listens on port 7017 of your machine. Inside the compose network it keeps port 27017, and its
replica set announces its member as `business-cockpit-mongo:27017`. So connect with a direct
connection, `directConnection=true`. Then the driver, or a database tool, stays on the address you
gave it and does not follow the announced member, whose port 27017 is the one inside the compose
network. No entry in `/etc/hosts` is needed.

The connection string is `spring.mongodb.uri`. Note the spelling: Spring Boot 4 moved these
settings out of `spring.data.mongodb`, so the key version 1 used is no longer read, and writing it
leaves the driver connecting to an unauthenticated `localhost:27017`.

```yaml
spring:
  mongodb:
    uri: mongodb://business-cockpit:business-cockpit@localhost:7017/business-cockpit?directConnection=true
```

Any MongoDB from 4.4 on works, and so do compatible databases.
[Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/introduction)
is in use and has a mode of its own, `mongodb.mode: AZURE_COSMOS_MONGO_4_2`, because it delivers
fewer change events than MongoDB does.

## The write concern

A write concern says when MongoDB counts a write as stored. The cockpit answers the BPMS adapter
that a report arrived as soon as the write came back, and the adapter never sends that report again.
So when a failover of the primary takes a write back, nobody ever sees that user task.

Write `majority`:

```yaml
mongodb:
  write-concern: majority
  write-concern-journal: true
```

A write which a majority of the replica set has stays there when the primary steps down, whatever
the size of the set is. The journal flag asks each acknowledging node to have the write on disk
before it answers. That is only needed where the replica set runs with
`writeConcernMajorityJournalDefault: false`. The delivered application sets both, because the
journal setting belongs to the database and the cockpit does not want to depend on it.

Write the value here and not into `spring.mongodb.uri`. The cockpit reads the result of every write,
because that is how it notices that somebody changed the same document first. A write whose result
is read that way never carries the write concern of the connection. So the driver understands a
`?w=majority` in the connection string and then throws it away. The start says so when it finds one.

The cockpit says on every start what it is really writing with. What each value costs:

| `mongodb.write-concern` | survives a failover | what the start says |
|---|---|---|
| `majority` | yes | nothing, this is what the delivered cockpit runs with |
| nothing, or `1` | no | a warning. A write which only the primary has is gone when that primary steps down before another node got it. It stays a warning, because an installation running one node has no failover to lose anything to |
| `1` plus a journal | no | the same warning. A journal protects the one node against a crash, not the replica set against a failover |
| `2` and up | cannot be decided here | a warning. Whether a number is a majority depends on how many nodes your replica set has, and the cockpit cannot see that. On a three node set, `2` is a majority, and `majority` says that without depending on the size |
| the name of a tag set | cannot be decided here | a warning. Which nodes a tag stands for is written in the configuration of the replica set. Below a majority it is the same loss |
| `0` | no | the start ends. Nobody acknowledges the write, so there is no result to read, and every document the cockpit versions is saved by reading how many documents the write changed |

`mongodb.write-concern-journal` is only read together with `mongodb.write-concern`. A journal flag
on its own is not a write concern, and a start which finds one alone says so and drops it.

### What a weak write concern does not cost

The user interface. The cockpit reads its own changes through a change stream, and a change stream
reports only what a majority of the replica set has. A write which a failover takes back never
reaches a browser, whatever the write concern was. The loss is in the other direction: the report is
gone and nobody notices, because the BPMS adapter was told it arrived.

### The write concern on Cosmos DB

Cosmos DB speaks the MongoDB protocol and is not a replica set. How durable a write is depends on
the consistency level of the account, not on the write concern the driver sends. So the table above
describes a server such an installation does not have. Read the consistency level of
your account to learn which write concerns are honoured and what a journal flag means there.

Two things still hold on Cosmos DB. `0` ends the start, because the cockpit needs the result
of its writes and that is decided in the driver and not in the server. And `majority` is the value
to write, because it is the one the cockpit does not warn about.

## Starting it

First the simulator, which serves the user directory and the login. The cockpit brings no
directory of its own: outside
the demo profile it expects an identity provider, usually one speaking OpenID Connect, and
[Security](Security) says how that is put in front of it. The profile `local` fills that seam with a
bean which loads the users over HTTP from `dev-shell-simulator.users-uri`, by default
`http://localhost:8079/dev-shell/user`. The simulator answers there because it carries the dev shell
simulator inside it, and the users it serves are the `dev-shell-simulator.users` block of its
configuration. It ships with one user, `test`. To serve others, write them in a `users.yaml` of the
same shape and start the simulator with `--spring.config.additional-location=./users.yaml`.

```sh
java --add-opens=java.base/java.lang=ALL-UNNAMED \
    -Dspring.profiles.active=rest-sync \
    -jar simulator.jar
```

Then the cockpit:

```sh
java -Dspring.profiles.active=local -jar bc.jar
```

`local` is the default profile of the delivered application, so a start without any profile is the
same start.

Up to 0.4.x the user interface is at [http://localhost:8080/](http://localhost:8080/) and asks
for a user name and a password. Take `test` and `test`. What you see then are two empty lists.
Nothing has been reported yet.

A jar of 1.0.0 or later has no user interface, see [Releases](Releases#up-to-100). Its APIs answer
at the same address. A page you open there sends the browser to the login form of the simulator, on
port 8079. Take `test` and `test` there too. Every user of the simulator has the password `test`,
which is one of the reasons this profile is for a demo and not for a deployment. After the login the
browser comes back to the cockpit with the cookie `bc`, and every request of the GUI API from that
browser is logged in. A request of the GUI API without a login gets 401 and no redirect, because a
program cannot follow a login form.

The simulator forgets the person once the login is done. So the next login asks again, and you can
log in as another user of the simulator. `/logout` at the cockpit removes the cookie.

### Without the simulator

The profile `basic-auth` logs a person in with a user name and a password, `test` for every user,
instead of sending the browser to the simulator. Use it with the dev shell simulator, which serves
the users but is no provider, and for `curl` and other scripts:

```sh
java -Dspring.profiles.active=local,basic-auth -jar bc.jar
curl -u test:test http://localhost:8080/gui/api/v1/app/current-user
```

The answer is 200 without a body, because only this answer brings the login cookie `bc`. Send that
cookie instead of the password from then on, and the same request answers the user. A request without
any login gets 401.

## What the first start tells you

The configuration of the delivered application is the one a standalone demo wants. A deployment of
your own writes its own `application.yaml`, and the shortest way to a complete one is to start the
application and read what it prints.

Two values end the start, and the message names all of them at once with an example each:

```
The Business Cockpit cannot start. It is missing 2 mandatory configuration values:

  spring.mongodb.uri
      The MongoDB the cockpit stores user tasks, workflows and modules in. It has to be a replica set: the user interface updates from its change stream.
      Example: spring.mongodb.uri: mongodb://localhost:27017/business-cockpit?directConnection=true
```

The other one is `business-cockpit.title-short`, which names the application in the user interface
and in the login prompt. `spring.mongodb.host` counts instead of the URI where you write the
connection out in parts.

Everything else is a warning, and the application runs. Each warning says which feature stays
switched off until it is configured:

* The BPMS API is off while `bpms-api.username`, `bpms-api.password` or `bpms-api.realm-name` is
  missing. Nothing can report anything, so both lists stay empty. The warning comes from the
  library, which looks for the chain `bpmsApiHttpSecurity` and does not find it.
* No JWT signing key means one is generated for this start only. It is never written to the log,
  because whoever has it can sign a login for any user. The warning shows how to create a key of
  your own: `openssl rand -base64 32`. Every restart without a key logs everybody out, and two
  instances sign differently, so a deployment sets `business-cockpit.jwt.hmacSHA256-base64` once.
  The profile `local` brings a key which anybody can read in the sources, and a key shorter than
  256 bits is too weak; both start with a warning.
* Kafka ingestion is off while only some of its three topics are named. It consumes all three or
  none.
* `business-cockpit.title-long` and `business-cockpit.application-version` only affect what the user
  interface shows.
* `business-cockpit.application-uri` and the sender address are asked for once e-mail notifications
  are switched on, because a notification carries a link back into the cockpit.
* A write concern which can lose a report is named on every start, and the line says what the
  cockpit is writing with. [The write concern](#the-write-concern) is the one warning which is
  about data rather than about a feature, and `mongodb.write-concern: 0` ends the start.

One default goes unreported, because the application runs either way:
`spring.threads.virtual.enabled`. Without it every open live-update stream and every proxied request
holds a platform thread.

Every key is on [Configuration](Configuration).

## Letting workflow modules report

A workflow module posts its reports to the cockpit's BPMS API, and that API asks for a user name and
a password:

```yaml
bpms-api:
  realm-name: BPMS-API
  username: reporting
  password: "{bcrypt}$2a$10$..."
```

The password carries the encoding it is written in, so `{noop}` for a plain one in a demo and
`{bcrypt}` for a real one. The workflow module writes the same user name and password under
`vanillabp.cockpit.rest.authentication`, which
[Connecting a workflow module](Connecting-a-workflow-module) describes. The client credentials flow
is the other way, for a deployment which already has an authorization server.

## Filling it with something

Two ways, and they answer different questions.

The simulator is already running if you followed the steps above. Open its
[test data form](http://localhost:8079/testdata/usertask/form) and press `Generate`, and ten user
tasks appear in the cockpit right away. They belong to no process instance, which is what makes them
cheap to make and useless for anything but looking at lists.

A real workflow module is the other way. The blueprint
[blueprint-workflowmodule-springboot-standalone-businesscockpit](https://github.com/vanillabp/blueprint-workflowmodule-springboot-standalone-businesscockpit)
is a small application which runs a workflow, reports it, and brings its own form for the user task.
That is the one to take when you want to see a task you can actually work on. It is built on the
version 1 adapters, so what it shows is right and how it is wired is not what this wiki describes.
