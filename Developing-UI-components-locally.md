A cockpit loads the parts of a workflow module at runtime. It reads the module's `bc-manifest.json`
and loads each part with `import()`, as
[Loading the parts of a workflow module](Loading-the-parts-of-a-workflow-module) describes. The
cockpit loads built files, not your sources. So hot module replacement does not work there: every
change to a form needs a new build of the module and a reload in the browser. And a cockpit, a
MongoDB and a BPMS have to run for any of it.

The dev shell is the way out. It is a small web application which stands in for the cockpit while
you write a form. Behind it runs the dev shell simulator, which answers what the cockpit would
answer. Neither a cockpit nor a BPMS runs while you work.

Up to version 0.4 the cockpit loaded modules with webpack module federation. The packages
`@vanillabp/bc-dev-shell-react`, `@vanillabp/bc-dev-shell-angular` and `@vanillabp/bc-dev-shell-vue`
on npmjs.com belong to that time and do not work with ES modules.

1. [What you build](#what-you-build)<br>
   ES modules and a manifest, the same build for the dev shell and for the cockpit.
1. [The dev shell](#the-dev-shell)<br>
   What it does, where it comes from, and where it differs from the cockpit on purpose.
1. [The dev shell simulator](#the-dev-shell-simulator)<br>
   Running it, giving it users, and pointing your workflow module at it.
1. [The proxy your dev server needs](#the-proxy-your-dev-server-needs)<br>
   The paths the dev server forwards, without which the shell stays empty.
1. [Running the backend of the module next to it](#running-the-backend-of-the-module-next-to-it)<br>
   The simulator, the workflow module and the dev shell, each in a terminal of its own.
1. [Developing inside the cockpit instead](#developing-inside-the-cockpit-instead)<br>
   What you gain and what it costs.

## What you build

A workflow module builds its user interface once, the same way for every cockpit. Each part is an
ES module of its own, an entry. A data entry is plain JavaScript without a framework and says what
to show. A visual entry defines the web components which show it. The build writes one file per
entry, with a hash of its content in the name, and then writes `bc-manifest.json`, which names the
entries. [Loading the parts of a workflow module](Loading-the-parts-of-a-workflow-module) has the
rules for the entries, the manifest and the names of the web components.

The cockpit frontend blueprints in
[vanillabp-blueprints](https://github.com/vanillabp-blueprints/blueprints) build this way, in
React, Vue and Angular. Start from one of them. Their build is plain npm, and these are the scripts
which matter here:

|         Script          |                                                                  What it does                                                                  |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `build:micro-frontends` | builds the entries and writes `bc-manifest.json` into `dist/micro-frontends`: with esbuild for React and Vue, with the Angular CLI for Angular |
| `check:entries`         | runs `bc-check-entries` of the module kit on that manifest                                                                                     |
| `test`                  | browser tests which load the build with the module host, as a cockpit does                                                                     |

`bc-check-entries` fails the build when a data entry imports a framework or a bare module name, or
when an entry the manifest names has no file. The browser tests load the build through
`createModuleHost` of `@vanillabp/bc-module-host`, the same loader a cockpit uses. So a part which
works in these tests loads in a cockpit, and you need no cockpit to find out.

The dev shell does not replace this build. You still build and test the module before you deliver
it. The dev shell is for the time in between, while you change a form many times an hour.

## The dev shell

The dev shell simulates the Business Cockpit for the developer of a module. It is written in the
framework of the module and imports the module's components directly from their source files, not
through the built visual entry. So the dev server swaps a component while you type.

It still draws each component the way the cockpit does: inside a host element with the name the
data entry returned, with an open shadow root, inside the same layout boxes of the page, and with
the theme of the cockpit. A form which works and looks right in the dev shell has to work and look
the same in the cockpit. Where the two differ, the dev shell has a bug.

What it does:

- It asks the data entries of the module, `UserTaskForm`, `WorkflowPage` and the others, with a
  real user task or case, as the cockpit does. It checks every web component name in the answer by
  the same rule as the cockpit, so a wrong name shows up here and not only in the cockpit.
- It takes the user tasks and the cases from the official GUI API of the simulator, through a
  generated client. There is no file with sample data.
- It hands the components `BcUserTask` and `BcWorkflow` with the same functions as the cockpit,
  `sendTo`, `receiveMessage` and `showNotification` included.
- It lets you choose a user from the users of the simulator, switch to another one, and choose no
  user at all.
- It offers every extension point of the cockpit, not only the page of a user task and of a case.
  A header button shows in a header, and a dialog opens modally.
- Its start page lists only the workflow modules the chosen user sees, see
  [Which workflow modules a user sees](#which-workflow-modules-a-user-sees).

### Where the dev shell comes from

A dev shell has to fit the user interface it stands in for, so it lives with that user interface.
A cockpit generated with the skill
[`business-cockpit-creator`](https://github.com/vanillabp/skills/tree/main/skills/business-cockpit-creator)
brings one dev shell package for each framework its workflow modules use,
`<scope>/bc-dev-shell-<framework>`, with the scope of your organisation. It takes the theme and the
types from the same packages as the cockpit. Its entry point follows the framework:
`bootstrapDevShell(elementId, options)` for React, an application config and a bootstrap function
for Angular, a component or a plugin for Vue. What you hand it is the same everywhere:

- the address of the GUI API, `/official-api/gui/api/v1` with the simulator,
- the functions of your data entries, imported from their source files,
- your components, by the names of their web components,
- the style your web components write into their shadow roots,
- the id of your workflow module,
- optionally `devShellPages`, pages only the dev shell shows, for example one which drives your
  process to the next user task. Each has an `id`, a title per language and a component. The start
  page links them, and they open under `/dev-shell-pages/<id>`. So a page you need while developing
  does not mean changing the dev shell package and publishing it again.

The start page also links a page with the columns of the lists. It calls the column functions of
your data entries `UserTaskList` and `WorkflowList` for the tasks and cases of the simulator and
shows the result as a table. Columns have no component of their own, so this is the place to find
a wrong `path` before the cockpit shows an empty cell.

The Business Cockpit repository itself publishes no dev shell package for ES modules. So the user
task blueprints have no dev shell yet, and their `npm run start` says so. The blueprint
`cockpit-process-driver-frontend` has a small dev shell of its own. It loads the built
micro-frontends with the module host, builds again when a source file changes, and needs a reload of
the page to show the change. It is a starting point for one purpose, not a replacement for the dev
shell of a generated cockpit.

### Where it differs from the cockpit on purpose

Know these differences, so you do not believe a form passed a check the dev shell never makes:

- There are no live updates. The simulator has no update stream.
- Nobody logs in. You choose a user, and the simulator writes a real token into the cookie the
  cockpit uses, but its data paths check nothing.
- The rules of the cockpit for who sees which user task or case are not copied. Only the list of
  workflow modules follows them.
- The GUI API has a prefix, `/official-api/gui/api/v1` instead of `/gui/api/v1`. Only the address
  of the client changes.
- Claim, assign and the other actions which change a user task are not simulated. The dev shell
  says so when a form calls one.

## The dev shell simulator

The dev shell renders your components. Something has to give them a user task to render. That is
the dev shell simulator, a small Spring Boot application which plays the two halves of the cockpit
your components touch. It takes the reports your workflow module sends, serves them back to the dev
shell, and supplies the users the shell lets you switch between. It runs on port 8079 and keeps
everything in H2.

It answers the real interfaces rather than pretending to, which is why it is an application and not
a mock inside the shell: what it answers has to be what the cockpit answers, or a form works here
and not there.

Each system the simulator plays gets a prefix of its own, and the path of the original goes below
it. The cockpit's official GUI API has the prefix `/official-api`, so the simulator answers it at
`/official-api/gui/api/v1`, where the cockpit answers `/gui/api/v1`. Of that API it answers a user
task, the task list, a case, the case list and the tasks of a case. It answers the workflow modules
the user signed in sees at `/workflow-module`, see
[Which workflow modules a user sees](#which-workflow-modules-a-user-sees). It also answers the user
signed in at `/app/current-user`, with their groups completed by the group hierarchies of the
registered workflow modules as the cockpit does it, and the notification settings of that user below
`/notifications`. It sends no notifications, so it offers no medium, and it keeps the settings in
memory only.

While no user is chosen, the simulator 1.0.0 answers `/app/current-user` with 200 and no body. Every
later release answers 401, as the cockpit does. A dev shell of your own takes both answers for "no
user is chosen", and any other error for an error.

A workflow module which calls the official GUI API with the generated client points it at the
simulator by one key, the address with the prefix:

```yaml
spring:
  http:
    serviceclient:
      official-gui-api:
        base-url: http://localhost:8079/official-api
```

The client adds `/gui/api/v1` itself, as it does for the cockpit.

What only the simulator answers, the last report about a user task and the workflow modules of a
named user at `/simulator-api` and the switch of users at `/dev-shell/user`, is described in an
OpenAPI file of its own, `apis/dev-shell-simulator-api/openapi/dev-shell-simulator-api.yaml`. It is
also inside the jar `io.vanillabp.businesscockpit:dev-shell-simulator-api-client`, so a test or a
dev shell generates its client from it.

Download the runnable jar of `io.vanillabp.businesscockpit:dev-shell-simulator` and write the users
you want to look at your screens as:

```yaml
dev-shell-simulator:
  users:
    - id: john
      email: john@doe.com
      first-name: John
      last-name: Doe
      groups: ADMIN, RISK_ASSESSMENT
      attributes:
        office365-uuid: 7bda0fe7-881e-4aa3-b0ee-258cddb71711
    - id: jane
      email: jane@doe.com
      first-name: Jane
      last-name: Doe
      groups: ADMIN
```

```shell
java -jar dev-shell-simulator-*-runnable.jar --spring.config.additional-location=./users.yaml
```

The groups matter. A form which shows a button to one group and not to another is exactly what the
user switch of the dev shell is for.

Then point your workflow module at it instead of at a cockpit:

```yaml
vanillabp:
  cockpit:
    rest:
      base-url: http://localhost:8079
```

The address ends with the port. The adapter adds the path of the cockpit's API, `/bpms/api/v1_1`,
by itself, and that path is the one the simulator answers. A report to version 1 at `/bpms/api/v1`
gets a 404, so a module whose adapter still reports version 1 needs a current adapter.

Everything the simulator holds lives in H2 in memory, so the drop-downs of the dev shell are empty
after every restart of it. Give H2 a file and they survive:

```shell
java -Dspring.datasource.url="jdbc:h2:file:./dev-shell-simulator.h2;DB_CLOSE_ON_EXIT=FALSE" \
    -jar dev-shell-simulator-*-runnable.jar \
    --spring.config.additional-location=./users.yaml
```

The drop-downs then also hold tasks and cases which are gone from your application and from the
engine. Delete the file when that starts confusing you.

### Extending the simulator

A project which needs more than the simulator answers, for example the answers of a system the
module talks to, extends it with an application of its own:

```java
@SpringBootApplication
@EnableConfigurationProperties(Properties.class)
@ComponentScan(basePackageClasses = { SimulatorApplication.class, DevShellSimulator.class })
public class SimulatorApplication extends DevShellSimulator {

  public static void main(String[] args) {
    SpringApplication.run(SimulatorApplication.class, args);
  }

}
```

The simulator brings its defaults in `dev-shell-simulator-defaults.yaml`, not in an
`application.yaml`: the port 8079, the H2 data source, the schema update and the key of the login
token. They count for your application as well, with the lowest priority. So your own
`application.yaml` names only what you want different, and the users. Nothing has to be copied, and a
default changed in a later release of the simulator reaches your application.

One of the defaults is `spring.jpa.open-in-view: false`. The simulator stores a report in one
transaction and repeats it when another report about the same task or case came first. Each attempt
needs an entity manager of its own, so the request must not hold one open. Keep it switched off.
If controllers of your own load lazy fields after their transaction, you can switch it on again,
but then two reports which arrive at the same moment may not both be kept.

### Another database than H2

If your application keeps the simulator's tables in a database of its own, let Liquibase create
them. The simulator ships the changelog `db/changelog/dev-shell-simulator.yaml`, and your changelog
includes it:

```yaml
databaseChangeLog:
  - include:
      file: db/changelog/dev-shell-simulator.yaml
```

Set `spring.jpa.hibernate.ddl-auto: validate`, because the default is `update`. Then a column the
changelog misses stops the start with its name, instead of failing every report with a 500.

The changelog writes the names of tables and columns in upper case, as the entities do. MySQL on
Linux tells table names apart by case, and Spring Boot's default naming looks for them in lower
case. Either start MySQL with `lower_case_table_names=1`, or set
`spring.jpa.hibernate.naming.physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl`.
The second also changes the names of the tables and columns of your own entities, so take it only
if they name them in `@Table` and `@Column`.

### What your module reports beyond the official API

A report about a user task carries more than the official API shows: who must not work on the task
(`excludedCandidateUsers`), who may see it although he is no candidate (`admittedUsers`), and how
notifications are delivered (`notificationDelivery`). The cockpit uses these values itself and sends
none of them to a user interface. To see what your module reports, ask the simulator for the last
report about a task:

```shell
curl http://localhost:8079/simulator-api/usertask/<user-task-id>/report
```

The answer is the last report which created, updated or ended the task, exactly as your module sent
it. A suspension or an activation does not replace it. A test of your module can read it the same
way. No cockpit answers this path, only the simulator, so never use it in a form.

### Which workflow modules a user sees

The cockpit lists a workflow module only for some users, and a cockpit user interface loads the
parts of a module which belong to no case from this list, for example a button in its header. Your
module decides who is on the list with the groups it registers, see
[Who sees which workflow module](Security#who-sees-which-workflow-module). A module which registered groups is
listed for the members of one of them. A module which registered no groups, or an empty list, is
listed for nobody, and asking for it by its id answers 404. So give your module a
`WorkflowModuleDetailsProvider` bean which names its groups.
The groups of a user are completed by the group hierarchies of all registered modules first.

The simulator answers this list the same way. For the user you switched to, it is at
`/official-api/gui/api/v1/workflow-module`, as the cockpit answers it at `/gui/api/v1/workflow-module`.
A dev shell which lets you choose a workflow module on its start page takes the list from there, so
it offers only the modules the chosen user sees. A test of your module names the user instead and
needs no login cookie:

```shell
curl "http://localhost:8079/simulator-api/workflow-module?user=jane"
```

```json
{ "modules": [ { "id": "loan-approval", "version": 0, "uri": "/wm/loan-approval" } ] }
```

The answer has the form of the cockpit's answer. The `uri` is the path below which a user interface
reaches the module, not the address the module registered. The `version` counts the registrations
of the module, starting at 0. An unknown user is answered with 404.

## The proxy your dev server needs

The dev shell runs on the dev server of your framework, the simulator on port 8079. So that the
cookie of the chosen user travels along and the browser sees only one origin, the dev server
forwards these paths:

|        Path        |                               Target                               |
|--------------------|--------------------------------------------------------------------|
| `/official-api/**` | `http://localhost:8079`, the user tasks and the cases              |
| `/dev-shell/**`    | `http://localhost:8079`, the users to switch between               |
| `/wm/<id>/**`      | your workflow module, when your forms call their own backend there |

Without `/dev-shell`, the user switch stays empty. Without `/official-api`, there is nothing to
pick. The dev shell is a single-page application, so the dev server also answers unknown paths with
its start page. The dev shell package of a generated cockpit brings this configuration for its dev
server.

The forms call their backend at `/wm/<workflowModuleId>/...`. In production the cockpit forwards
these calls to the workflow module. During development the dev server does it, for example from
`/wm/loan-approval/` to `http://localhost:8080/loan-approval/`. So a form calls the same paths in
the dev shell and in production.

## Running the backend of the module next to it

You need no application with a database and no BPMS installation. The backend blueprints of the
cockpit start the workflow module the way their tests do, with an embedded BPMS and a database in
memory. Their READMEs say how, under "Running the backend for the development of the user
interface". In short, with three terminals:

1. Start the dev shell simulator, or the simulator of your module which extends it, on port 8079,
   with your users.
2. Start the workflow module. It reports to the simulator and answers on port 8080. In the Spring
   Boot blueprints this is `mvn -pl loan-approval spring-boot:test-run` with the profile of a BPMS,
   for example `-Dspring-boot.run.profiles=camunda7`.
3. Start the dev shell with the dev server of your frontend.

Then start a case of your process. Its first user task shows up in the drop-down of the dev shell,
and you open its form there.

## Developing inside the cockpit instead

Some teams want to develop directly in the cockpit. The form then runs in the real cockpit, so no
difference between the dev shell and the cockpit can hide. That is the advantage.

It costs two things. The whole cockpit has to run, with MongoDB, where the dev shell needs only the
simulator and its database in memory. And the cockpit loads your parts with `import()` from the
built files, so it does not update them while you type. Every change needs a build of the module
and a reload in the browser.
