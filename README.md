# architecture

> Architecture PoC

**2018. A component is not a file. It is a folder, with one file for each concern, and one more file that stacks them by hand.**

> [!WARNING]
> Archived, for archaeological purposes only. This is an old experiment, kept public as a record of how an idea grew. It is not maintained and not meant for use. The idea lives on in [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts), and it runs in [Stockroom](https://fernandocamargo.github.io/framework-demo/).

## The idea

In 2018 a React component was usually one file that kept growing: markup, state, styles and data in the same place. Here each component is a folder, and each concern has its own file.

```
components/fields/date-range/
  render.js           the markup, and nothing else
  style.js            the CSS, handed to the render as a class name
  statics.js          the display name, the prop types, the defaults
  initial-state.js    the state it starts with
  reducers.js         how that state changes
  events.js           what the user can do
  composition.js      the stack: one wrapper for each file above
  index.js            export default compose(Render)
```

The stack is the part that matters:

```js
// composition.js
export default compose(
  withStyle,
  withStateHandlers(initialState, reducers),
  withHandlers(events),
  setStatics(statics)
);
```

## Where to look

- `src/components/fields/date-range/`: a small component with every layer.
- `statics.js` in any folder: the display name is the folder's path, for example `Fields/DateRange`.
- `src/behaviors/db/`: a component can declare its own data in a `db.js` beside it. This behaviour runs the declaration and tracks what is loading.

## Where it was going

47 folders have a `composition.js` that stacks their files by hand, and 46 of them have the same `index.js`. When folders are wired this alike, a machine can do the wiring.

The road from here is mostly about deleting `composition.js`.

## The road

One idea, tried again and again: a component is a folder, each concern is a file, and the wiring is not the developer's job.

| Year | Attempt | What it tried |
|---|---|---|
| **2018** | **[architecture](https://github.com/fernandocamargo/architecture)** | **The folder, wired by hand. You are here** |
| 2020 | [titd](https://github.com/fernandocamargo/titd) | The first macro: translations named after their folder |
| 2021 | [butws](https://github.com/fernandocamargo/butws) | One macro and one core for the whole component |
| 2021 | [uniform](https://github.com/fernandocamargo/uniform) | A macro that writes a form field's props |
| 2021 | [heatug](https://github.com/fernandocamargo/heatug) | The app's root as a macro |
| 2022 | [Lab](https://gist.github.com/fernandocamargo/044f133b2152e30dc37c2a608535bbb0), a gist | Seven files, one lazy component |
| 2023 | [sankara](https://github.com/fernandocamargo/sankara) | State from folders. Two stubs |
| 2023 | [swc.ts](https://gist.github.com/fernandocamargo/93a351e50c6733b607b76508a17e858d) and [🧠.ts](https://gist.github.com/fernandocamargo/d0114fdd16b3f192c8490aad8119c674), two gists | The folder names the component. 31 lines that assemble one |
| 2025 | [nodh-sandbox](https://github.com/fernandocamargo/nodh-sandbox) | A shadow root, a lazy render, a skin chosen by a setting |
| 2025 | [flesh-cage](https://github.com/everything-dies/flesh-cage) | That hunch as a styling library |
| 2026 | [no-joy](https://github.com/everything-dies/no-joy) | A Vite plugin, and a TypeScript server plugin that types what it injects |
| 2026 | [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts) | The framework. Try it in [Stockroom](https://fernandocamargo.github.io/framework-demo/) |
