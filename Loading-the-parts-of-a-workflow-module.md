The cockpit shows lists. What a user sees after a click on a row comes from the workflow module: the
form of a user task, the page of a case, the columns of its rows. The module builds these parts as
plain ES modules and names them in one small file, `bc-manifest.json`. The cockpit's user interface
reads that file through the proxy at `/wm/<workflowModuleId>/` and loads each part with `import()`
when it needs it. No import map, no shim and no federation library are needed.

If you build a workflow module, start from one of the cockpit frontend blueprints in
[vanillabp-blueprints](https://github.com/vanillabp-blueprints/blueprints). They build the manifest,
the entries and the web components the way this page describes, in React, Vue and Angular, and they
test them with the same loader a cockpit uses. Read [The manifest](#the-manifest),
[Data entries and visual entries](#data-entries-and-visual-entries) and
[The names of the web components](#the-names-of-the-web-components) once. Everything below that is
reference, for the day something does not load.

1. [Self-contained ES modules](#self-contained-es-modules)<br>
   Why every entry brings everything it needs, and what that buys.
1. [The manifest](#the-manifest)<br>
   The one file which names the entries of a module and its build.
1. [Extension points](#extension-points)<br>
   The places in the cockpit where a module puts a part, and the four every cockpit has.
1. [Data entries and visual entries](#data-entries-and-visual-entries)<br>
   Plain functions which say what to show, and web components which show it.
1. [Which row loads what](#which-row-loads-what)<br>
   The three fields of a user task and a case which lead to the manifest.
1. [One registry and one loader](#one-registry-and-one-loader)<br>
   The single place in the cockpit which loads module parts.
1. [Ask, load, draw](#ask-load-draw)<br>
   The three steps every part goes through, and what the user sees when one fails.
1. [A new build of a module](#a-new-build-of-a-module)<br>
   How the cockpit takes up a new deployment without a reload of the page.
1. [Nothing is shared](#nothing-is-shared)<br>
   Every module brings its own framework, in its own version.
1. [The names of the web components](#the-names-of-the-web-components)<br>
   Prefix, build id and short name, and the check the cockpit runs on each name.
1. [The page of a user task or a case](#the-page-of-a-user-task-or-a-case)<br>
   One web component for the whole page, or one per area.
1. [The header and dialogs](#the-header-and-dialogs)<br>
   Extension points outside the two pages.
1. [The event protocol](#the-event-protocol)<br>
   How a part asks the cockpit to claim a task or to show a notification.

## Self-contained ES modules

An entry is one part a module offers, for example `UserTaskForm`. Every entry is an ES module which
brings everything it needs. It imports only files of its own module, by relative paths. It has no
bare import like `import 'react'` which the page would have to resolve, and it expects nothing from
the cockpit or from another module.

The browser loads such a file with `import(url)` and keeps it by its address. That is all the
cockpit uses. So the cockpit and each workflow module pick their own framework, their own version
and their own build tool. A Vue cockpit shows a React form and an Angular case page on the same
page, and a module upgrades its framework without asking anybody.

The entries of one module may share files. The bundler puts the framework into one chunk, and every
visual entry of the module imports that chunk. The browser loads it once, because it is the same
address. So the framework of a module is loaded once per module, not once per form.

Every entry lies below `/wm/<workflowModuleId>/`, where the cockpit serves the module through its
proxy. That is the origin of the cockpit, so a Content Security Policy needs nothing beyond
`script-src 'self'`.

The proxy passes the path on as the browser sent it, still encoded. It only replaces
`/wm/<workflowModuleId>/` with the path of the module's `workflow-module-uri`. So a business id
with a slash, sent as `%2F` in a path like `/wm/<workflowModuleId>/api/loan-request/a%2Fb`, reaches
the module as `/api/loan-request/a%2Fb`, one segment and not two. Other escapes such as `%20` or
`%C3%A4` stay as they are too. The query reaches the module with the same names and values, but the
proxy writes it anew, so a space may arrive as `%20` where the browser sent `+`.

An encoded slash is allowed below `/wm/` only. Anywhere else the cockpit refuses it with `400`, as
Spring Security does by default, and below `/wm/` it refuses a path whose `%2F` would form a `.` or
`..` segment. An application which defines its own `HttpFirewall` bean keeps it, and then decides
itself whether an encoded slash gets through. A workflow module which runs on Tomcat has to accept
`%2F` itself as well, because Tomcat refuses it with `400` by default. Set `encodedSolidusHandling`
of its connector to `decode` or `passthrough`, and allow the encoded slash in its own firewall.

```mermaid
flowchart LR
    UI["Cockpit user interface<br>registry and loader"]
    subgraph C["Business Cockpit server"]
        GUI["GUI API<br>/gui/api/v1"]
        PROXY["Proxy<br>/wm/&lt;module&gt;/"]
    end
    subgraph W["Workflow module"]
        M["bc-manifest.json"]
        D["data entries<br>UserTaskList, UserTaskForm, ..."]
        V["visual entries<br>forms and pages"]
    end

    UI -- "which modules, which rows" --> GUI
    UI -- "manifest and entries, with import()" --> PROXY
    PROXY --> M
    PROXY --> D
    PROXY --> V
```

## The manifest

A module describes its entries in `bc-manifest.json`, at the root of its web path. The cockpit
reaches it at `/wm/<workflowModuleId>/bc-manifest.json`:

```json
{
  "manifestVersion": 1,
  "buildVersion": "1.4.0",
  "buildTimestamp": "2026-10-16T09:30:00Z",
  "entries": {
    "UserTaskList": "entries/user-task-list-3f9a1c2b.js",
    "WorkflowList": "entries/workflow-list-77e0d415.js",
    "UserTaskForm": "entries/user-task-form-8b21de90.js",
    "WorkflowPage": "entries/workflow-page-c40a7f13.js",
    "AssessRiskForm": "entries/assess-risk-form-5c0e7a21.js",
    "RidePage": "entries/ride-page-0f6b2c85.js"
  }
}
```

|       Field       |                                        Meaning                                         |
|-------------------|----------------------------------------------------------------------------------------|
| `manifestVersion` | the version of this format, `1` today; a cockpit refuses a higher one it does not know |
| `buildVersion`    | the version of the module's build; the loader compares it to notice a new build        |
| `buildTimestamp`  | when the module was built; the loader compares it the same way                         |
| `entries`         | entry name to file; the file is relative to the manifest                               |

A field this version does not know is allowed and ignored. A file in `entries` must stay below the
web path of the module. So it is a relative path: no address with a scheme like `https:`, nothing
which starts with `//` or `/`, and no `..`. `?v=...` or `#...` at its end is allowed. The loader
refuses a manifest which breaks these rules, with a note which names the module.

New builds get new file names. The bundler puts a hash of the content into every file name, so the
browser can never take an old file for a new one. A bundler which cannot do that appends
`?v=<build id>` to each file in the manifest. `buildVersion` alone is not enough, because a version
like `1.4.0-SNAPSHOT` stays the same over many builds. The manifest itself has a fixed name. The
module serves it with `Cache-Control: no-cache`, and the loader asks for it with
`fetch(url, { cache: 'no-cache' })`.

The entry names are the keys, without `./` in front. The names of the data entries are fixed, see
[Extension points](#extension-points). The names of the visual entries, here `AssessRiskForm` and
`RidePage`, are the module's choice, and a data entry names them.

Any bundler which writes ES modules works. The build writes one file per entry with the content hash
in its name, and then writes `bc-manifest.json` from the bundler's own list of outputs. A short
script does the second step. Nothing is marked as external, because the entries share nothing with
the page. The React and Vue blueprints build their entries with esbuild. The Angular blueprint
builds them with the Angular CLI (`ng build` with the `application` builder of `@angular/build`),
the way every Angular project builds, so the usual Angular documentation and help apply. Its entry
point imports each entry with `import()`. The CLI writes each of them as an ES module of its own
with a hash in its name, as it does for a lazy loaded route, and lists its outputs in
`browser-stats.json` when `statsJson` is on. The script after the build reads that list. Plain
esbuild cannot compile Angular components, so do not build Angular with it.

## Extension points

An extension point is a place in the cockpit where a workflow module may put a part. The general
functions of a cockpit, like the lists, claiming or the notifications, are built into the cockpit
itself. They are no extension points.

Every cockpit has these four. They are the data entries of the module kit
[`@vanillabp/bc-module-kit`](https://github.com/vanillabp/business-cockpit-module-kit), with the
same names for their exports:

|     Entry      |                               What the module exports                                | Where the cockpit uses it |
|----------------|--------------------------------------------------------------------------------------|---------------------------|
| `UserTaskList` | `userTaskListColumns`, a function from a user task to its columns                    | the task lists            |
| `WorkflowList` | `workflowListColumns`, a function from a case to its columns                         | the case list             |
| `UserTaskForm` | `userTaskForm`, a function from a user task to a visual entry and its web components | the page of a user task   |
| `WorkflowPage` | `workflowPage`, a function from a case to a visual entry and its web components      | the page of a case        |

An organisation may add more, for example `Header` for buttons in the header of its cockpit, see
[The header and dialogs](#the-header-and-dialogs). The cockpit and the modules of one organisation
agree on that list.

The entry name is the contract, and so is the name of its export. A module which names
`UserTaskForm` but exports its function under another name is loaded and shows nothing. The cockpit
writes that to the console, with the module id.

A module whose manifest does not name an entry is no error. The cockpit ignores it, without a note
to the user. Only an entry which is named and fails to load is worth a note. The other way round
holds too: a manifest may name an entry this cockpit does not know, for example `Header` in a
cockpit without a header. The cockpit never loads it. So a module which offers `Header` works in
every cockpit.

## Data entries and visual entries

There are two kinds of entries.

- A data entry tells the cockpit something: the columns of a row, which form a user task gets,
  which page a case gets. It exports plain JavaScript functions. `UserTaskList`, `WorkflowList`,
  `UserTaskForm` and `WorkflowPage` are data entries.
- A visual entry defines web components which draw something: the forms of the user tasks, the
  pages of the cases. It exports nothing. When the browser evaluates it, it calls
  `customElements.define` for its web components, and each of them draws into its own shadow DOM.

A data entry is small JavaScript without a framework. That matters, because the cockpit loads data
entries of many modules at once. A task list with rows of ten modules must not load ten frameworks
before it draws its first row.

`UserTaskForm` and `WorkflowPage` are data entries for a second reason. A module has many forms,
usually one per process and task definition. The function of `UserTaskForm` looks at
`bpmnProcessId` and `taskDefinition` and names the visual entry of the form. So every form is a file
of its own, and the cockpit loads only the form the user opens:

```js
// UserTaskForm: plain JavaScript, it imports no form
import { names } from '../element-names.js';

export const userTaskForm = (userTask) => {
  if (userTask.bpmnProcessId !== 'TaxiRide') return undefined;
  switch (userTask.taskDefinition) {
    case 'assessRisk':
      return {
        entry: 'AssessRiskForm',
        element: {
          all: names.userTask('TaxiRide', 'assessRisk', 'page'),
          body: names.userTask('TaxiRide', 'assessRisk', 'form'),
          actions: names.userTask('TaxiRide', 'assessRisk', 'actions'),
        },
      };
    default:
      return undefined;
  }
};
```

The function names web components as strings. It never imports a form, because an import would
pull the form and its framework into the data entry.

The module kit ships a script without dependencies, `bc-check-entries`, which the build of a module
runs. It reads `bc-manifest.json` and fails the build when

- the manifest breaks a rule of [The manifest](#the-manifest), or an entry it names has no file,
- a data entry, together with every file it imports, is larger than the limit, by default 32 KB
  before compression,
- a data entry, or a file it imports, has a bare import like `react`, or imports a file outside the
  folder of the manifest,
- a data entry, or a file it imports, contains code of a framework such as React, Vue, Angular,
  `zone.js` or Lit.

The limit holds for data entries only. A visual entry may be as large as its framework makes it.

## Which row loads what

Three fields of each user task and each case of the GUI API say what to load. They have the same
names in both:

|       Field        |                                         Meaning                                          |
|--------------------|------------------------------------------------------------------------------------------|
| `workflowModuleId` | the workflow module the row comes from                                                   |
| `uiUriType`        | a type agreed between the cockpit's user interface and the module; it decides what opens |
| `uiUri`            | the `uiUriPath` the module reported, unchanged                                           |

First the address. A `uiUri` which starts with `http://` or `https://` is a whole address and stays
as it is. Every other `uiUri` is a path of the module, and the address is `/wm/<workflowModuleId>/`
plus this path.

Then `uiUriType` decides what happens with the address. The server stores the value and never reads
it. The values are a convention between a cockpit's user interface and its workflow modules. The
usual ones:

- `ES_MODULES`: the address is the manifest of the module. Usually the module reports the path
  `/bc-manifest.json`, so the cockpit loads the parts named in
  `/wm/<workflowModuleId>/bc-manifest.json`.
- `EXTERNAL`: the address is a page of the module's own. The cockpit opens it in a window or tab of
  its own and loads nothing into its page.

A row with a `uiUriType` the cockpit does not know is still shown. The user is told that it cannot
be opened here.

## One registry and one loader

No list, no page and no header loads a module part on its own. One central place does it, the
module host `@vanillabp/bc-module-host`, which the cockpit's user interface wraps in the code of its
framework. The browser tests of a workflow module use the same package, so a module is tested the
way a cockpit loads it.

1. The registry. After the user signed in, the user interface calls
   `GET /gui/api/v1/workflow-module` once. The answer lists the modules the user may see, and it
   stays in memory. A module whose `uri` is empty has nothing to load.
2. The loader. It is the only code which calls `import()` for a module. A component only asks it:
   "give me the entry `UserTaskForm` of the module `taxi-ride`". The loader answers with a promise
   of the exports of the entry.

What the loader does:

- It reads the manifest of each module on its own, so a module which does not answer does not stop
  the others. A module without a manifest (404) has nothing to load, and the loader does not ask it
  again in this session.
- A row of a module which is not in the registry yet, because the module registered after the page
  loaded, makes the loader ask `GET /gui/api/v1/workflow-module/{id}` for that module.
- It loads an entry with `import(new URL(file, manifestUrl).href)`. It keeps one promise per pair of
  module and entry, and it stores the promise before the file is fetched. So every caller gets the
  same promise, also one which comes while the first load still runs, and each file is fetched once.
- Before it asks a part of a module, it reads the manifest again when its last read is older than a
  minute, see [A new build of a module](#a-new-build-of-a-module).

## Ask, load, draw

Every part comes into a page in three steps. Each step has its own loading state and its own error.
The steps are the same on the page of a user task, on the page of a case, in the header and in a
dialog.

1. Ask. The cockpit asks the loader for the data entry, for example `UserTaskForm`, and calls its
   function with the user task or the case. The answer is `undefined`, or the names of web
   components together with the visual entry which defines them. Nothing visible is loaded yet. The
   cockpit checks every name, see [The names of the web components](#the-names-of-the-web-components).
2. Load. If every web component is defined already, the cockpit draws at once. That is the usual
   case for the second task of the same kind. Otherwise it asks the loader for the visual entry, and
   waits for each web component with `customElements.whenDefined(name)`, by default for at most 10
   seconds.
3. Draw. The cockpit creates the element with `document.createElement(name)`, sets its properties
   and listens for its requests, see [The event protocol](#the-event-protocol).

| Step |                 Error                  |                       What the user sees                       |
|------|----------------------------------------|----------------------------------------------------------------|
| ask  | the data entry fails to load           | a note and a button which loads again                          |
| ask  | the function answers `undefined`       | no error: this module has no form for it                       |
| ask  | a name breaks the rule of the prefix   | a note which names the module, the name and the prefix         |
| load | the visual entry fails to load         | a note and a button which loads again                          |
| load | a web component is not defined in time | a note which names the module, the entry and the web component |
| load | an earlier build defined the name      | a note that the module was updated, and a button to reload     |
| draw | creating the element throws            | a note which names the module and the web component            |

A failed load stays failed until the user tries again. A web component which is not defined in time
is a bug of the module, so the cockpit also writes the module id, the entry and the name to the
console.

The cockpit runs the steps only when a part is about to be shown. It does not preload. What it
loaded once is used again.

## A new build of a module

A workflow module is deployed again while users have the cockpit open. The cockpit then drops what
it loaded from that module and loads the new build the next time a part of it is needed. The user
does not reload the page.

The manifest is the only place which names the build of a module. Before the loader asks a part of a
module, it looks at when it read the manifest last. If that is longer ago than a minute, it reads the
manifest again. A module which sends an `ETag` or a `Last-Modified` header answers
`304 Not Modified` when nothing changed, so such a check costs one small request. If `buildVersion`
or `buildTimestamp` differ from the manifest the loader holds, the module has a new build.

Then the loader drops the old manifest and every promise of the module's entries. Web components
already on the page stay until their page is left, so a form the user is filling in is not swapped
while they type. The next ask goes to the new build.

Two things of the browser shape this. `import()` keeps a module per address for the life of the
page, so a new build needs new file names. And a name of a custom element can be defined only once
per page, so the web components of a new build need new names. That is why the names carry a build
id, see the next sections.

A module whose names carry no build id works as long as it is not deployed again. After a new build,
its data entry answers with a name an earlier build defined already. The cockpit then does not load
the new visual entry. It shows a note that the module was updated, with a button which reloads the
page.

## Nothing is shared

The cockpit shares nothing with the modules, and the modules share nothing with each other. Only the
module kit and DOM events cross the line. Every module brings its own framework in its own version.

Shadow DOM keeps the DOM and the styles of a web component apart, not its JavaScript. Every module
runs in the same `window`, with the same `customElements` registry. So a module puts nothing on
`window` which another part reads, registers no global CSS, and loads no polyfill which changes a
global API. The most common such polyfill is `zone.js`. That is why an Angular module runs zoneless,
with `provideZonelessChangeDetection()`.

What a web component of a module does:

- It attaches an open shadow root and renders everything into it, its styles included.
- It reads its input from properties the cockpit sets: `userTask` on the page of a user task,
  `workflow` on the page of a case, and `language` and `currentUser` everywhere.
- It renders again when the cockpit sets a property again, for example after the update stream said
  the user task changed.
- It asks the cockpit for anything through [the event protocol](#the-event-protocol).
- It frees the resources of its framework in `disconnectedCallback`.

The theme of the cockpit reaches the shadow DOM as CSS custom properties, for example
`--bc-color-primary`, which every shadow tree inherits.

The module kit has `defineBcElement`, which builds such a web component from three plain functions
of the module: `mount`, `update` and `unmount`. So no module writes the shadow root and the protocol
by hand.

## The names of the web components

All modules define their web components in the one `customElements` registry of the page. Two
modules must never use the same name, and a new build must not use the names of the old one. So
every name has three parts:

```text
taxi-ride-mvaro4w0-taxi-ride--assess-risk--form
└ prefix ┘└ build ┘└ short name ────────────┘
```

- The prefix comes from the module id. It keeps the modules apart.
- The build id is new for every build. It keeps the builds of one module apart.
- The short name holds the BPMN ids of the workflow or the user task and the name of the part.

The prefix is `elementPrefix(workflowModuleId)` of the module kit. It puts a hyphen before an upper
case letter which follows a lower case letter or a digit, makes every letter lower case, replaces
every run of other characters with one hyphen, and puts `wm-` in front when the result does not
start with a letter:

|     Module id     |       Prefix      |
|-------------------|-------------------|
| `taxi-ride`       | `taxi-ride`       |
| `TaxiRide`        | `taxi-ride`       |
| `loan_approval.2` | `loan-approval-2` |
| `4711`            | `wm-4711`         |

The short name is `<process>--<part>` for a workflow, `<process>--<task>--<part>` for a user task,
and a plain name without `--` for anything else, like a button of the header. Two hyphens go between
the segments, so the short name can be split again and two different tasks never get the same name.

A module builds its names with `createElementNames(workflowModuleId, buildId)` of the module kit.
Its build writes the module id and the build id into a small file first. The build id is the time of
the build in milliseconds in base 36, `Date.now().toString(36)`:

```js
// src/element-names.js
import { createElementNames } from '@vanillabp/bc-module-kit';
import { WORKFLOW_MODULE_ID, BUILD_ID } from './bc-build.js';

export const names = createElementNames(WORKFLOW_MODULE_ID, BUILD_ID);
// names.userTask('TaxiRide', 'assessRisk', 'form') === 'taxi-ride-mvaro4w0-taxi-ride--assess-risk--form'
// names.workflow('TaxiRide', 'page')               === 'taxi-ride-mvaro4w0-taxi-ride--page'
// names.custom('price-chart')                       === 'taxi-ride-mvaro4w0-price-chart'
```

`WORKFLOW_MODULE_ID` must be the id the module registers with at the cockpit. If it differs, the
cockpit refuses every name of the module.

The cockpit checks every name before it loads anything. It refuses a name which

- is not a valid name of a custom element, or is a reserved one,
- does not start with the prefix of its module and a hyphen,
- or starts with the longer prefix of another module. A module `taxi` may not use the name
  `taxi-ride-confirm` when there is a module `taxi-ride`.

A refused name is not loaded and not drawn. The check does not ask for the build id, so a name
without it is accepted. Such a module then needs a reload of the page after each new build, see
[A new build of a module](#a-new-build-of-a-module).

## The page of a user task or a case

The functions of `UserTaskForm` and `WorkflowPage` answer like this:

```ts
userTaskForm: (userTask: UserTask) => BcPageParts | undefined;
workflowPage: (workflow: Workflow) => BcPageParts | undefined;

interface BcPageParts {
  entry: string;                // the visual entry which defines the web components
  element: string | PageAreas;  // one web component, or one per area
}
type PageAreas = { [area: string]: string };   // area -> name of a web component
```

- `undefined`: the function does not know this user task or this case.
- `element` is a string: one web component fills the whole page. It is the area `all`.
- `element` is an object: per area, the web component which fills it. It may name `all` as well.

Every cockpit knows the area `all`. Which other areas exist is the choice of the organisation which
builds the cockpit. The usual ones are `body` for the main area, `information` at the top of a
column on the right, and `actions` at the bottom of that column, where "Complete" never scrolls away.
The cockpit draws the areas of the object it knows. If it knows none of them, it draws `all`. If the
object has neither, the page says that the module has no form for it. So a module which names `all`
and the areas runs in a cockpit with areas and in one without. The blueprints do exactly that.

The areas of one page often talk to each other. For example, "Complete" in `actions` only becomes
active once the form in `body` has its required fields. For this the user task and the case have
`sendTo(target, message)` and `receiveMessage(handler)`. The cockpit carries such a message from one
area to the other as a DOM event. An all-in-one form needs no messages.

### A diagram of the process

A part which shows the process, for example the page of a case with the steps done so far, draws
the BPMN file with [bpmn-js](https://bpmn.io/toolkit/bpmn-js/), the `Viewer` or the
`NavigatedViewer`. Mark the current step and the steps done with markers and overlays, and put the
two stylesheets of bpmn-js into the shadow root with your own style. Import bpmn-js only in the
visual entry of that part, so it gets a chunk of its own and loads only when the diagram is shown.
It comes from npmjs, also if the npm registry of your organisation does not mirror it. Keep the
bpmn.io logo in the corner of the diagram: the bpmn.io license forbids removing it. A picture of a
diagram for a document comes from the same renderer, with
[`bpmn-to-image`](https://github.com/bpmn-io/bpmn-to-image).

## The header and dialogs

Every further extension point follows the same pattern. The module names a data entry in its
manifest, and its function says what there is. A visual entry defines the web components. A cockpit
with a header, for example, asks the data entry `Header` of every module the user may see:

```ts
header: (currentUser) => Array<{ element: string, entry: string }> | undefined;
```

`element` is the name of a web component, and `entry` names the visual entry which defines it. The
cockpit loads that visual entry only when the header is drawn.

Every cockpit offers modal dialogs. A part asks for one with the action `cockpit.openDialog`, which
names the web component of the dialog and its visual entry. The cockpit loads the entry, draws the
web component above everything, and resolves the request when the dialog closes itself with
`cockpit.closeDialog` and a result.

## The event protocol

A part of a module gets functions, for example `claim()` on a user task. The part calls them like
ordinary functions which return a promise. Below that, the module kit turns the call into a DOM event
on the web component, and the cockpit answers with an event on the same element.

The request:

```ts
element.dispatchEvent(new CustomEvent('bc-request', {
  bubbles: false,
  composed: false,
  detail: { requestId: crypto.randomUUID(), action: 'userTask.claim', args: { userTaskId: '4711' } },
}));
```

The cockpit answers every request exactly once:

```ts
element.dispatchEvent(new CustomEvent('bc-response', { detail: { requestId, ok: true, result } }));
// or
element.dispatchEvent(new CustomEvent('bc-response', {
  detail: { requestId, ok: false, error: { code: 'REFUSED', status: 409, message: '...' } },
}));
```

|       Code       |                            Meaning                             |
|------------------|----------------------------------------------------------------|
| `UNKNOWN_ACTION` | this cockpit does not know the action; a module may fall back  |
| `REFUSED`        | the server refused it; `status` carries the HTTP status        |
| `FAILED`         | the request did not get through, for example a network error   |
| `NO_TARGET`      | `sendTo` named an area which has no web component on this page |
| `TIMEOUT`        | no answer within 30 seconds, or the timeout the caller passed  |
| `DISCONNECTED`   | the element left the page before the answer came               |

The actions every cockpit answers:

|             Action            |                                   `args`                                  |           `result`          |
|-------------------------------|---------------------------------------------------------------------------|-----------------------------|
| `userTask.open`               | `userTaskId`                                                              | nothing                     |
| `userTask.navigateToWorkflow` | `userTaskId`                                                              | nothing                     |
| `userTask.claim`              | `userTaskId`                                                              | nothing                     |
| `userTask.unclaim`            | `userTaskId`                                                              | nothing                     |
| `userTask.assign`             | `userTaskId`, `userId`                                                    | nothing                     |
| `userTask.unassign`           | `userTaskId`, `userId`                                                    | nothing                     |
| `workflow.navigateToWorkflow` | `workflowId`                                                              | nothing                     |
| `workflow.getUserTasks`       | `workflowId`, `activeOnly`, `limitListAccordingToCurrentUsersPermissions` | an array of user tasks      |
| `page.sendTo`                 | `target`, `message`                                                       | nothing                     |
| `page.subscribe`              | none; the area is the one of the element                                  | `subscriptionId`            |
| `page.unsubscribe`            | `subscriptionId`                                                          | nothing                     |
| `cockpit.showNotification`    | `level`, `text`, `sticky`                                                 | nothing                     |
| `cockpit.openDialog`          | `element`, `entry`, `data`                                                | what the dialog closed with |
| `cockpit.closeDialog`         | `result`                                                                  | nothing                     |

The claim and assign actions resolve once the server accepted the change. The new state reaches the
part when the cockpit sets the `userTask` property again. An organisation's own extension points add
actions under a prefix of their own. An older cockpit answers a new action with `UNKNOWN_ACTION`,
and the module decides what to do.
