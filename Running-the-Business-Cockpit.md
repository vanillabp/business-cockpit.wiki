The Business Cockpit is published as a runnable jar. You need a MongoDB behind it and a handful of
configuration values, and the application itself tells you which ones are still missing.

This page is about running the delivered cockpit as it is. Taking the cockpit as a dependency of an
application of your own is [Building a custom Business Cockpit](Building-a-custom-Business-Cockpit).

1. [What you need](#what-you-need)<br>
   The jar, the database, and the user directory the demo profile expects.
1. [MongoDB](#mongodb)<br>
   Why it has to be a replica set, and how to get one locally.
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
a snapshot from GitHub Packages. Rename it to something short, `bc.jar` for instance.

A MongoDB, described below.

Java 21.

And, for the demo profile `local`, something serving the user directory. That profile has no users
of its own: it loads them at startup from `http://localhost:8079/dev-shell/user/all`, and a start
which cannot reach that address fails. Two of the repository's own tools answer there, the simulator
and the [dev shell simulator](Developing-UI-components-locally#the-dev-shell-simulator), and the
simulator is the one started below. A real deployment answers this from its identity provider
instead, which [Security](Security) describes.

## MongoDB

MongoDB has to run as a replica set. The cockpit reads MongoDB's change stream to update a list
while somebody is looking at it, and MongoDB offers change streams on a replica set only. A single
member is a replica set too, so this is not about running three servers.

For a local setup take the compose file of the repository:

```sh
cd development
docker-compose up -d business-cockpit-mongo-setup
```

Its replica set announces its member under the name `business-cockpit-mongo`, so that name has to
resolve on your machine. Add it to `/etc/hosts`, or to `C:\Windows\System32\drivers\etc\hosts` on
Windows:

```
127.0.0.1       business-cockpit-mongo
```

The connection string is `spring.mongodb.uri`. Note the spelling: Spring Boot 4 moved these
settings out of `spring.data.mongodb`, so the key version 1 used is no longer read, and writing it
leaves the driver connecting to an unauthenticated `localhost:27017`.

```yaml
spring:
  mongodb:
    uri: mongodb://business-cockpit:business-cockpit@localhost:27017/business-cockpit?directConnection=true
```

`directConnection=true` is what makes the local one work without the hosts entry from the cockpit's
own side: it skips the member discovery the announced name comes from. A tool connecting to the
replica set still needs the name.

Any MongoDB from 4.4 on works, and so do compatible databases.
[Azure Cosmos DB for MongoDB](https://learn.microsoft.com/en-us/azure/cosmos-db/mongodb/introduction)
is in use and has a mode of its own, `mongodb.mode: AZURE_COSMOS_MONGO_4_2`, because it delivers
fewer change events than MongoDB does.

## Starting it

First the simulator, which serves the user directory. The cockpit brings none of its own: outside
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

The user interface is at [http://localhost:8080/](http://localhost:8080/) and asks for a user name
and a password. Take `test` and `test`. Every user of the local directory has the password `test`,
which is one of the reasons this profile is for a demo and not for a deployment.

What you see then are two empty lists. Nothing has been reported yet.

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
  missing. Nothing can report anything, so both lists stay empty.
* No JWT signing key means one is generated for this start and printed for copying. Every restart
  then logs everybody out, and two instances sign differently, so a deployment sets
  `business-cockpit.jwt.hmacSHA256-base64` once.
* Kafka ingestion is off while only some of its three topics are named. It consumes all three or
  none.
* `business-cockpit.title-long` and `business-cockpit.application-version` only affect what the user
  interface shows.
* `business-cockpit.application-uri` and the sender address are asked for once e-mail notifications
  are switched on, because a notification carries a link back into the cockpit.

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
