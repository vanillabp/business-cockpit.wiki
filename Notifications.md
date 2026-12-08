The cockpit tells users about work by e-mail. It does not send a mail at the moment a task is
reported. Once a minute it looks at the user tasks which changed since its last look, decides who
should hear about each change, and sends those mails. Nothing is sent until an operator switches the
e-mail medium on and each user switches notifications on for themselves. If you only want mails to
go out, set `business-cockpit.notification.smtp.enabled`, `business-cockpit.notification.smtp.from`,
`spring.mail.host` and `business-cockpit.application-uri`, then ask your users to open their
notification settings.

What people ask most often is when a mail comes and who gets it. A mail comes for four kinds of
change: a new task, a task offered to a user by name, a taken-over task which somebody else
completed, and a taken-over task which the process cancelled. A new task which names people as
candidates is mailed to these people only, and not to the members of its groups. A mail reaches
only users who logged in
within the last 90 days, and it is late by up to one interval, which is one minute by default. A
workflow module can force a mail or stop it per task with `notificationDelivery`. The rest of this
page explains each of these rules and what happens when a mail cannot be sent.

1. [Switching it on](#switching-it-on)<br>
   What the operator configures, and what each user has to do.
1. [When a mail is sent](#when-a-mail-is-sent)<br>
   The four kinds of notification and the cycle which finds them.
1. [Who gets a mail](#who-gets-a-mail)<br>
   Visibility, named candidates, the initiator, active users and the settings of each user.
1. [What the workflow module decides](#what-the-workflow-module-decides)<br>
   `notificationDelivery` with `USER_CONFIG`, `FORCE` and `SUPPRESS`.
1. [What a mail looks like](#what-a-mail-looks-like)<br>
   Templates, language, links and the address a mail goes to.
1. [Delivery, retries and several cockpit instances](#delivery-retries-and-several-cockpit-instances)<br>
   The outbox, how often the cockpit tries again, and how a cluster shares the work.
1. [A medium of your own](#a-medium-of-your-own)<br>
   How a custom cockpit adds a medium or replaces the e-mail one.

## Switching it on

The operator switches the e-mail medium on. These are the keys you need, the full list with every
default is in [Configuration](Configuration#titles-live-updates-and-e-mails):

```yaml
business-cockpit:
  application-uri: https://cockpit.example.com
  notification:
    smtp:
      enabled: true
      from: cockpit@example.com
spring:
  mail:
    host: smtp.example.com
    port: 587
```

`application-uri` is needed because every mail links back into the cockpit. The start asks for it,
and for the sender address, as soon as the medium is switched on. All other `spring.mail.*` keys,
like a user name, a password or TLS, are read by Spring Boot itself.

Then each user switches notifications on. A user who never opened the notification settings gets
no mail, not even about a task which is assigned to them. In the settings a user chooses the media
for all workflows and may make an exception for single workflows. An exception for one workflow
wins over the setting for all of them. "None" switches every medium off for that scope. A workflow
here means a kind of business case: the workflow module and the BPMN process of the case. A task of
a process which the case started by a call activity counts for the case.

The same page shows the address the mails go to. It starts with the address the login knew, and the
user may change it. It has to be one mailbox, like `jane@example.com` or
`Jane Doe <jane@example.com>`. A list of addresses or a group is refused.

## When a mail is sent

There are four kinds of notification:

| Kind | When | Who |
|---|---|---|
| `CREATED` | A new task was reported | Every user who can see the task in the task list, unless the task names people as candidates, see [Who gets a mail](#who-gets-a-mail) |
| `CANDIDATE_USER` | A user was named as a candidate of a task | That user, once, at the time they become a candidate |
| `COMPLETED` | A task which somebody had taken over was completed | The assignee, but only if somebody else completed it |
| `CANCELED` | A task which somebody had taken over was cancelled by the process | The assignee |

There is no mail for other changes. A changed due date, a changed title or a task given to another
group sends nothing. Taking over a task, or assigning it to somebody, sends nothing either.

The cockpit does not react to a report directly. A job runs every
`business-cockpit.notification.interval`, one minute by default. Each run reads the tasks whose
`updatedAt` lies between the end of the last run and now, works out the notifications, writes them
into an outbox in MongoDB, and then sends what is in the outbox.

```mermaid
flowchart LR
  report[Workflow module reports a task] --> tasks[(user tasks)]
  tasks -- every interval: changed since last run --> scan[Decide kind and recipients]
  users[(users: settings, last login)] --> scan
  dir[User directory: groups] --> scan
  scan --> outbox[(notification_outbox)]
  outbox --> send[Send per medium]
  send --> mail[SMTP server]
```

So a mail is late by up to one interval, and a little more while the mail server is slow. A task
which is reported and ended within the same interval gets no `CREATED` mail, only the mail about
its end, because there is nothing left to work on.

The very first run of a new installation starts from "now". Tasks reported before that are
not announced. After a restart the cockpit goes on from where the last run stopped, so changes made
while it was down are announced after the start.

## Who gets a mail

A user gets a mail only if all of this holds:

* The user logged in at least once. The address and the settings are stored with the record the
  login writes.
* The user used the cockpit within `business-cockpit.notification.recipients-active-within`, 90 days
  by default. Each request of a logged-in user counts. A user who was away longer gets mail again
  after the next login.
* The user directory still knows the user. A user removed from it gets no more mail.
* The user's settings allow the medium for the workflow of the task, unless the workflow module
  forces the mail.

For `CREATED` the user must also be able to see the task. That is the case when the user is the
assignee, when one of the user's groups is a candidate group of the task (the group hierarchy is
taken into account, as it is in the task list), or when the task names nobody at all. A task which
names nobody is visible to everyone, so every active user with notifications on gets a mail about
it. A user named as a personal candidate gets `CANDIDATE_USER` instead of `CREATED`. A user whom the
task excludes by name gets nothing, even if one of their groups would see the task.

A task which names people as candidates says who is meant to work on it. Then only these people get
a mail. The members of its candidate groups still see the task in their task list, but they get no
`CREATED` mail. This holds as long as at least one of the named people is not also excluded by
name. A task whose named people are all excluded is mailed to its groups as before. The assignee of
a task which was reported as taken over still gets `CREATED`, because the task is addressed to
them in person. A person added as a candidate later gets `CANDIDATE_USER`, and the groups get
nothing for it. Users admitted as readers with `admittedUsers` never get a mail about a new task.

The cockpit leaves out the user who caused a change. It reads that from the `initiator` the
workflow module reports with each change, see
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks#who-caused-it-the-initiator).
This applies to every recipient of a new task, however they see it: as the assignee, through a
candidate group, or because the task names nobody. It also applies to a new personal candidate and
to the assignee of a completed task. `FORCE` does not change this. A workflow module which reports
no initiator makes the cockpit notify these users about their own actions.

Each user gets each kind of notification about one task at most once per medium. A unique index on
the outbox makes sure of that, so two runs which see the same change do not send two mails.

These rules are checked twice: when the mail is planned, and again right before it is sent. A
planned mail waits in the outbox until the next run, and longer when sending fails. If in the
meantime the user left the user directory, switched the medium off, or can no longer see the task,
the mail is dropped. The same happens when the workflow module now suppresses mails for the task,
when a new task already ended, when a personal candidate is no longer one, and when the recipient of
`COMPLETED` or `CANCELED` is no longer the assignee. Who caused the change is not checked again. A
dropped mail is not retried, see [Delivery, retries and several cockpit instances](#delivery-retries-and-several-cockpit-instances).

## What the workflow module decides

A workflow module sets `notificationDelivery` on the details of a user task. It decides per task
whether the users' own settings count:

| Value | Effect |
|---|---|
| `USER_CONFIG` | Default. Each user's notification settings decide |
| `FORCE` | Every recipient gets the mail through every medium, whatever their settings say. The mail says that it cannot be switched off |
| `SUPPRESS` | The cockpit sends nothing about this task. Use it when your application sends its own message |

`FORCE` does not widen the set of recipients. The rules of [Who gets a mail](#who-gets-a-mail) still
apply, so a user who was away for longer than the active window or who cannot see the task gets no
mail. A forced task which names people as candidates is mailed to these people only. How to set the field is described in
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit-spi-for-java/wiki/Reporting-workflows-and-user-tasks).

## What a mail looks like

A mail is made from two [Freemarker](https://freemarker.apache.org/) templates: `email-header` for
the subject and `email-body` for the text. The cockpit looks for `.ftlh` first and then `.ftl`. An
`.ftlh` template makes an HTML mail, an `.ftl` template a plain text one. The delivered templates
include both, so the default mail is HTML. They are in English. A template with a language suffix,
like `email-body_de.ftlh`, is used for users of that language. The language is the one stored for
the user, or `business-cockpit.default-locale` if none is stored. The same language picks the titles
of the task in the mail.

The templates are read from `business-cockpit.notification.templates.email`. The value starts with
`classpath:` or `file:`. A directory of the file system lets an operator change the wording without
a new build, and a change is picked up while the cockpit runs. [Configuration](Configuration#titles-live-updates-and-e-mails)
has the details.

A template can use these values:

| Name | What it holds |
|---|---|
| `notificationType`, `notificationTypeName` | The kind of notification, like `CREATED` |
| `forced` | `true` if the workflow module forced the mail |
| `taskTitle`, `workflowTitle`, `taskDefinitionTitle` | The titles the workflow module reported, in the language of the user. If the module did not report that language, the one of `business-cockpit.default-locale` is taken, then English, then any language there is |
| `businessId` | The business id of the task |
| `baseUri` | `business-cockpit.application-uri` without a slash at the end |
| `taskPath`, `taskListPath` | The paths of the task page and of the task list in the language of the user |
| `userTask` | The whole user task, for example `userTask.id` |
| `userDetails` | The recipient, with `id` and `email` |

The delivered body links the task as `${baseUri}/${taskPath}/${userTask.id}` and the task list as
`${baseUri}/${taskListPath}`. A German user gets `/aufgabe/<id>`, everybody else `/task/<id>`. A user
interface with other paths sets `business-cockpit.notification.task-path.<language>` and
`task-list-path.<language>`.

Each recipient gets a mail of their own, so no address is shown to other recipients.

## Delivery, retries and several cockpit instances

Every planned mail is a document in the collection `notification_outbox`, one per user task, kind,
recipient and medium. The send step groups the open documents by task, kind and medium and hands
each group to the medium in one call. A document is marked as sent once its mail went out: the
field `sentAt` holds the time.

When a mail cannot be sent, the document stays open and is tried again in the next run. The e-mail
medium tells the cockpit which recipients failed, so the others are not mailed twice. Each failed
run counts one attempt. After `business-cockpit.notification.max-delivery-attempts` attempts, 120 by
default, which is two hours at an interval of one minute, the cockpit stops trying and logs an
error. The first two failures are logged as warnings, the later ones as errors. To send a stopped
notification again, set its `attempts` field in MongoDB back to `0`.

Some cases are not failures and are not retried. A user without any address is skipped with a log
line. An address stored before addresses were checked, which is not one mailbox, is skipped with a
warning. A task which no longer exists drops its open notifications, and so does a mail which no
longer fits the task or the recipient, see [Who gets a mail](#who-gets-a-mail). A dropped document
is not marked as sent. It gets `droppedAt`, the time it was dropped, and `droppedBecause`, the check
it failed, like `the user no longer sees the task`. It is never sent or retried, and setting
`attempts` back does not bring it back. So a document is in one of three states: open (neither
field), sent (`sentAt`) or dropped (`droppedAt`). A cockpit before 1.0 does not know `droppedAt`
and would send dropped documents, so do not run it against the same database afterwards.

Sent and dropped documents are kept for `business-cockpit.notification.cleanup-sent-older-than`, 48 hours by
default, and removed by a job which runs every `business-cockpit.notification.cleanup-interval`,
hourly by default.

Several cockpit instances can run against the same database. Only one of them looks for changes in
a run. It holds a lease in the collection `notification_poll_state`, which another instance takes
over after five minutes if the holder dies. The instance gives the lease back before it sends what
is in the outbox, so another instance may start its run and send at the same time. Before an
instance sends a group, it claims each of its documents in the outbox. Only one instance gets the
claim of a document, so each mail goes out once, even with a slow mail server. A claim holds for ten
minutes. If an instance dies while it sends, another instance takes its documents over after that
time. Only in one case does a user get a mail twice: an instance sent the mail and died before it
could mark the document as sent. So delivery is still at least once, but a second mail needs a
crash.

Scheduling must be switched on for all of this. A custom cockpit which switches Spring's scheduling
off sends no notifications, see [Building a custom Business Cockpit](Building-a-custom-Business-Cockpit).

## A medium of your own

A medium is a Spring bean which implements `io.vanillabp.cockpit.notification.NotificationService`.
The cockpit uses every such bean it finds. A custom cockpit adds a medium, for example a chat
message, by adding a bean, and it replaces the e-mail medium by declaring its own
`EmailNotificationService` bean. The delivered beans step back when one of your own is present.

The interface has five methods. `getType()` is the technical name, like `email`. It is the key of
the user's setting and the name of the template directory. `getName()` is the name shown in the
settings page per language. `getRecipientConfiguration` and `saveRecipientConfiguration` read and
store what a user has to enter for this medium, such as an address. `sendNotification` gets the
recipients and the user task, with the kind of notification and the forced flag set on the task.

A medium which can reach some recipients and not others throws a `NotificationDeliveryException`
with the ids of the users it could not reach. Then only these are tried again. Any other exception
makes the cockpit try the whole group again. A medium which wants to use Freemarker templates like
the e-mail one can extend `AbstractTemplatingNotificationService`.
