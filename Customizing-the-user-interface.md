The cockpit ships with a user interface written in React. It is a full application, not a skeleton,
and for a first deployment it is usually enough. Change the theme and you have your colours and your
fonts; that is one file.

Beyond that the honest answer is that you copy it. The React application is delivered inside the
library, and a cockpit of its own takes that copy as the starting point of an application it then
maintains. This page says what that gets you and where it hurts.

1. [Changing the look](#changing-the-look)<br>
   The theme object, and the colour names the lists insist on.
1. [The packages](#the-packages)<br>
   Which of the three NPM packages a cockpit user interface uses and which a workflow module does.
1. [Copying the application](#copying-the-application)<br>
   What a copy has to keep working, and what it costs.
1. [Another framework](#another-framework)<br>
   What a user interface of your own has to answer, and what is missing today.

## Changing the look

The delivered user interface is built on [Grommet](https://v2.grommet.io/), and its theme is one
exported object, `theme` from `@vanillabp/bc-shared`. It is a Grommet `ThemeType` whose parts are
written with `styled-components`, and it sets colours, the font, and the look of tables, buttons,
form fields and layers.

The application applies it in one place:

```tsx
<Grommet theme={theme} full>
```

Replace that object with one of your own and everything follows. There is no configuration key for
it, because a theme is code.

A few colour names are not decoration. The list components pick a colour by the state of a row, so a
theme of your own has to define `list-default`, `list-new`, `list-updated`, `list-ended` and
`list-removed_from_list`, their `list-text-*` counterparts, and `list-refresh`, `link`,
`placeholder` and `accent-1` through `accent-4`. Leave one out and the rows in that state are drawn
without a colour.

The font is loaded separately, through `@fontsource/roboto` imports in the application's bootstrap
file, so a different font is a different import there.

## The packages

Three packages are published, and which one you need depends on which side you are on.

| Package | Who uses it |
|---|---|
| `@vanillabp/bc-types` | Both. The TypeScript types: `Column`, `ListItem`, `Person`, `Translatable`, and the two enriched objects `BcUserTask` and `BcWorkflow` |
| `@vanillabp/bc-shared` | Both. The components and types a workflow module writes its forms against, the default list cell, and the theme |
| `@vanillabp/bc-ui` | A cockpit user interface. The lists, the pages, and the part which loads a workflow module's federated components |

A workflow module needs the first two and never the third, which is what keeps a form from pulling a
whole cockpit in. [User task forms and status sites](User-task-forms-and-status-sites) is that side.

## Copying the application

The React application lives in the library's `src/main/webapp`. Copy it into your own application,
change what you want, and let your build produce the static files your Spring Boot application
serves.

Two things a copy has to keep. It has to set `window.i18n` to an `i18next` instance, because the
components of `@vanillabp/bc-ui` register their own texts on it and register nothing where it is
unset. And it has to keep the module federation configuration of the delivered application: the
cockpit shares `react`, `react-dom`, `react-router-dom`, `grommet`, `i18next` and `react-i18next`
with the modules it loads, and a federated form built against those versions fails when the host no
longer offers them.

What a copy costs is the usual thing. Every later release of the cockpit changes the original, and
your copy does not follow along. What the cockpit expects of its user interface, which is what the
GUI API answers and what the federated parts are handed, is not written down anywhere but in the
code you copied.

## Another framework

The delivered React application is not the only user interface a cockpit could have. Everything it
does it does through the GUI API, which is an OpenAPI contract with a generated TypeScript client
next to it, so an application in any framework could answer the same screens.

Two things stand in the way today, and both are worth knowing before you plan around them.

The cockpit's own components are React components. They are published as React libraries, and
nothing packages them as web components, whatever an older README may have said. A user interface in
another framework therefore builds its own lists, its own pages and its own login rather than
embedding the ones which exist.

And the part which loads a workflow module's forms understands one kind. Of the two values of
`ui-uri-type`, `EXTERNAL` needs nothing but a window to open, while `WEBPACK_MF_REACT` means module
federation. So a cockpit written elsewhere would have to bring its own way of loading a module's
parts, and the forms of the workflow modules it loads are React either way.

This is the least finished part of the Business Cockpit, and it is where most of the effort goes in
practice. Every organisation brings its own framework, its own version of it, its own component
library and its own design, so the delivered application gets copied and rebuilt, and the copy then
drifts away from what the cockpit expects. Writing down what a cockpit user interface has to do,
precisely enough that one can be built without reading the React sources, is planned and does not
exist yet. Until it does, the React application is the specification, and reading it is the way to
build another one.
