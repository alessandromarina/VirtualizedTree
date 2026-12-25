# VirtualizedTree: headless virtualized tree for React

[![ci](https://img.shields.io/github/actions/workflow/status/alessandromarina/VirtualizedTree/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/alessandromarina/VirtualizedTree/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/alessandromarina/VirtualizedTree?style=flat-square)](LICENSE)
![React](https://img.shields.io/badge/React-18%2B-20232A?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)

A virtualized tree view for React. It renders only the rows visible in the viewport, plus a
configurable overscan, so the number of DOM rows does not grow with the tree. It supports single and
multiple selection, keyboard navigation and ARIA semantics.

You tell it how to read an id, a label and the children from your own item type. It does not depend
on a data model or on a styling stack.

- Language: TypeScript
- Framework: React 18 or newer
- Version: 2.0.0
- License: MIT

## Author

- Alessandro Marina (AlessandroMarinaPode@gmail.com)

## Implementation status

Legend:

- 🟢: Implemented
- 🟡: Work in progress
- 🔴: Not implemented

| Feature                                                       | Status |
| ------------------------------------------------------------- | ------ |
| `useVirtualizedTree`, headless core                           | 🟢     |
| Virtualized rows with configurable overscan                   | 🟢     |
| Single and multiple selection                                 | 🟢     |
| Keyboard navigation and ARIA semantics                        | 🟢     |
| Scroll to an item by id                                       | 🟢     |
| Expansion on hover or on selection                            | 🟢     |
| Skins: vanilla, Tailwind, CSS Modules, styled-components, MUI | 🟢     |
| Tests on the behaviour and on every skin                      | 🟢     |

## Overview

![Five skins over the same core](docs/five-skins.png)

The same tree of 10134 nodes, rendered with five styling technologies over one shared state and one
shared core. Across all five panels only 110 rows exist in the DOM.

![Selection, keyboard focus and row actions](docs/vanilla-detail.png)

## Architecture: one core, several skins

All the behaviour lives in `core/useVirtualizedTree.ts`: flattening the tree, the virtualization
window, selection semantics, keyboard navigation, focus tracking and the ARIA attributes. It
contains no styling and its only dependency is React.

Each skin is a thin component (roughly 80 to 130 lines of markup) that spreads the props the hook
hands out and paints them with its own styling technology:

| Folder         | Styling                             | Extra dependency                           |
| -------------- | ----------------------------------- | ------------------------------------------ |
| `vanilla/`     | Inline styles + one `<style>` block | none                                       |
| `tailwind/`    | Utility classes                     | Tailwind CSS (build-time only)             |
| `css-modules/` | `*.module.css`                      | none at runtime                            |
| `styled/`      | CSS-in-JS                           | `styled-components` (or Emotion, same API) |
| `mui/`         | `sx` and the MUI theme              | `@mui/material`, `@mui/icons-material`     |

One self-contained file per technology would read better for whoever copies a single file, but it
would mean five copies of the virtualization math, the keyboard handling and the selection rules,
and five places to fix the same bug.

For another UI kit, take `vanilla/` and swap the elements for your kit's primitives: Chakra, Mantine
and Ant Design all map onto plain `div`s one to one. For shadcn/ui, take `tailwind/`, which uses the
same model of classes over unstyled elements.

## Demo

```shell
cd examples/demo
npm install
npm run dev
```

A Vite app with the five skins side by side, an industrial-plant tree of about ten thousand nodes, a
selection mode switch, expand-all and per-row alert badges. `npm run screenshots` rebuilds the two
images above with Playwright and fails if the page logs an error.

## Requirements

- `react` >= 18 (uses `useId`)
- nothing else for `vanilla/` and `css-modules/`; see the table above for the others

## Installation

The package is not on npm. Copy the `core/` folder plus the one skin folder you want, or keep this
folder somewhere and reference it as a local dependency:

```json
"dependencies": {
  "virtualized-tree": "file:../path/to/VirtualizedTree"
}
```

Import the skin you use directly. There is no root file that re-exports every skin, because it would
pull `styled-components` and MUI into a project that installed neither.

```tsx
import VirtualizedTree from "virtualized-tree/vanilla";
import { useVirtualizedTree } from "virtualized-tree";
```

## Basic usage

```tsx
import { useCallback, useState } from "react";

import VirtualizedTree from "virtualized-tree/vanilla";

type Node = { id: string; name: string; children?: Node[] };

function MyTree({ data }: { data: Node[] }) {
  const [expanded, setExpanded] = useState<string[]>([]);
  const [selected, setSelected] = useState<string[]>([]);

  const getItemId = useCallback((item: Node) => item.id, []);
  const getItemLabel = useCallback((item: Node) => item.name, []);
  const getItemChildren = useCallback((item: Node) => item.children, []);

  return (
    <div style={{ height: 500 }}>
      <VirtualizedTree
        items={data}
        getItemId={getItemId}
        getItemLabel={getItemLabel}
        getItemChildren={getItemChildren}
        itemsExpanded={expanded}
        onExpandedItemsChange={setExpanded}
        itemsSelected={selected}
        onSelectedItemsChange={setSelected}
      />
    </div>
  );
}
```

The tree fills `100%` of its parent's height: give the parent an explicit height, as above, or a flex
layout that resolves to one.

## Memoize your accessor functions

`getItemId` and `getItemChildren` are dependencies of the memoized pass that flattens the tree. If
you pass new inline functions on every render, the tree flattens its entire expanded structure again
on every parent render, including the rows that are not visible. Wrap them in `useCallback`, or
define them outside the component when they close over nothing.

`getItemLabel` and `renderItemActions` are not dependencies of that pass. They are called only for
the rows on screen, so inline lambdas are fine there.

## Props

Every skin takes the hook options below, `getItemLabel`, the optional `renderItemActions` and its
own styling props.

| Prop                    | Type                                     | Required | Default    | Description                                                                                                                                                                                                                                                                                            |
| ----------------------- | ---------------------------------------- | -------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `items`                 | `T[]`                                    | yes      | -          | Root-level items.                                                                                                                                                                                                                                                                                      |
| `getItemId`             | `(item: T) => string`                    | yes      | -          | Stable unique id for an item.                                                                                                                                                                                                                                                                          |
| `getItemLabel`          | `(item: T) => string`                    | yes      | -          | Display label. Called only for visible rows.                                                                                                                                                                                                                                                           |
| `getItemChildren`       | `(item: T) => T[] \| undefined`          | no       | -          | Returns an item's children, if any.                                                                                                                                                                                                                                                                    |
| `itemsExpanded`         | `string[]`                               | yes      | -          | Ids of expanded items (controlled).                                                                                                                                                                                                                                                                    |
| `onExpandedItemsChange` | `(ids: string[]) => void`                | yes      | -          | Called when a node is expanded or collapsed.                                                                                                                                                                                                                                                           |
| `itemsSelected`         | `string[]`                               | yes      | -          | Ids of selected items (controlled).                                                                                                                                                                                                                                                                    |
| `onSelectedItemsChange` | `(ids: string[]) => void`                | yes      | -          | Called when the selection changes.                                                                                                                                                                                                                                                                     |
| `selectionMode`         | `"single" \| "multiple"`                 | no       | `"single"` | `"multiple"` enables shift-click ranges and ctrl/cmd-click toggle.                                                                                                                                                                                                                                     |
| `renderItemActions`     | `(item: T, itemId: string) => ReactNode` | no       | -          | Extra controls at the end of a row. Clicks inside do not select the row.                                                                                                                                                                                                                               |
| `itemHeight`            | `number`                                 | no       | `32`       | Row height in px. Must be fixed: the virtualization math depends on it.                                                                                                                                                                                                                                |
| `indentWidth`           | `number`                                 | no       | `20`       | Indentation per depth level, in px.                                                                                                                                                                                                                                                                    |
| `overscan`              | `number`                                 | no       | `5`        | Extra rows rendered above and below the viewport.                                                                                                                                                                                                                                                      |
| `scrollToItemId`        | `string \| null`                         | no       | -          | Set an id to scroll it into view.                                                                                                                                                                                                                                                                      |
| `onScrollComplete`      | `() => void`                             | no       | -          | Called after a `scrollToItemId` scroll settles.                                                                                                                                                                                                                                                        |
| `scrollBehavior`        | `ScrollBehavior`                         | no       | `"smooth"` | Passed to `scrollTo`.                                                                                                                                                                                                                                                                                  |
| `scrollSettleMs`        | `number`                                 | no       | `300`      | Delay before `onScrollComplete` fires.                                                                                                                                                                                                                                                                 |
| `ariaLabel`             | `string`                                 | no       | -          | Accessible name for the tree.                                                                                                                                                                                                                                                                          |
| `hoverExpand`           | `boolean`                                | no       | `false`    | Hovering a chevron temporarily expands the node; it stays open while the pointer is on that row or one of its descendants, then closes. Clicking the chevron or a descendant keeps it open; clicking the row itself does not. Leaving the tree closes it. While hover-open, `aria-expanded` is `true`. |
| `expandOnSelect`        | `boolean`                                | no       | `false`    | Selecting (not deselecting) a collapsed node with children also expands it.                                                                                                                                                                                                                            |

Per-skin styling props:

| Skin          | Props                                                                                   |
| ------------- | --------------------------------------------------------------------------------------- |
| `vanilla`     | `className`, `style`, plus the CSS variables below                                      |
| `tailwind`    | `classNames` (`root`, `row`, `rowSelected`, `rowFocused`, `toggle`, `label`, `actions`) |
| `css-modules` | `className`, plus the CSS variables below                                               |
| `styled`      | `className`                                                                             |
| `mui`         | `sx`, `itemSx`, `labelSx`                                                               |

`vanilla` and `css-modules` read these custom properties, so you can theme them without touching the
component: `--vt-row-hover`, `--vt-row-selected`, `--vt-focus-ring`, `--vt-toggle`,
`--vt-toggle-hover`, `--vt-label`, `--vt-font-size`.

## Using the hook directly

If none of the skins fits, write your own: the hook returns behaviour and geometry, and no style.

```tsx
const tree = useVirtualizedTree({ items, getItemId, getItemChildren, itemsExpanded, ... });

<div {...tree.containerProps} className='my-tree'>
  <div role='presentation' style={{ height: tree.totalHeight, position: "relative" }}>
    <div role='presentation' style={{ transform: `translateY(${tree.offsetY}px)` }}>
      {tree.rows.map((row) => (
        <div key={row.id} {...tree.getRowProps(row)} style={{ height: tree.itemHeight, paddingLeft: row.indentPx }}>
          {row.hasChildren && <div {...tree.getToggleProps(row)}>{row.isExpanded ? "-" : "+"}</div>}
          <span>{getItemLabel(row.item)}</span>
        </div>
      ))}
    </div>
  </div>
</div>
```

`containerProps` carries the ref, `role="tree"`, `tabIndex`, the aria wiring and the scroll, keyboard
and focus handlers. `getRowProps` carries the row id, `role="treeitem"`, `aria-level`,
`aria-selected`, `aria-expanded`, `data-tree-focus` and the click handler. Each `row` also exposes
`isSelected`, `isExpanded`, `hasChildren`, `depth`, `indentPx` and `isFocusVisible`.

## Accessibility and keyboard

`role="tree"` on the container, `role="treeitem"` on the rows, with `aria-level`, `aria-selected`,
`aria-expanded`, `aria-multiselectable` and `aria-activedescendant`. DOM focus stays on the
container, so scrolling can unmount the focused row without losing focus.

| Key               | Action                                                                     |
| ----------------- | -------------------------------------------------------------------------- |
| `Down` / `Up`     | Move focus one row                                                         |
| `Right`           | Expand, or move to the first child if already expanded                     |
| `Left`            | Collapse, or move to the parent if already collapsed                       |
| `Home` / `End`    | First / last row                                                           |
| `Enter` / `Space` | Select the focused row (with `Shift` or `Ctrl`/`Cmd` in `"multiple"` mode) |

The focus ring is drawn only after keyboard interaction, never on a mouse click. The hook tracks
pointer and focus events because `:focus-visible` does not apply here: the styled element is the
row, while the element that has DOM focus is the container.

## Notes and known trade-offs

- Row height is fixed. The virtualization is `index * itemHeight`; variable heights would need a
  measurement cache and an offset index.
- The `vanilla` skin emits a `<style>` element per mounted tree. The rules are identical, so they
  only show up as duplicates in the DOM if you mount several trees.
- `types/css-modules.d.ts` is for typechecking this repo. Next.js and Vite already declare
  `*.module.css`; copying that file into a project that also declares it makes TypeScript complain
  about a duplicate declaration.
- With `selectionMode="single"`, clicking the only selected row again deselects it. The component
  this was extracted from did the same.

## Development

```shell
npm install
npm run format:check
npm run typecheck
npm test
```

The 15 tests use `node:test` and jsdom, with no test framework:

- Behaviour, on the vanilla skin: only a window of rows rendered out of 10000, ARIA attributes,
  expansion order, single and multiple selection, keyboard navigation, when the focus ring shows,
  `scrollToItemId` with its settle callback, and clicks on row actions not selecting the row. One
  skin is enough here, because all five share `core/`.
- Smoke, on all five skins: each one mounts, renders the right rows, selects, collapses, renders row
  actions, and logs zero React warnings. The last check catches mistakes in a skin, such as a
  styled-components prop leaking to the DOM.

The tests are bundled with esbuild before running (`scripts/test.mjs`). `@mui/material` and
`styled-components` ship CommonJS without an ESM export map, so bare Node gives you the namespace
object instead of the default export and the skins fail to render. Bundling first reproduces what
webpack, Vite and Next do, and it is also what lets the CSS Modules skin be tested.

`--test-force-exit` is passed to the runner because jsdom leaves a timer handle open that survives
`window.close()`, so the process would never exit on its own. `--test-timeout` still catches a hang.

## Repository layout

| Path                                                       | Content                                           |
| ---------------------------------------------------------- | ------------------------------------------------- |
| `core/`                                                    | The hook, with all the behaviour and no styling   |
| `vanilla/`, `tailwind/`, `css-modules/`, `styled/`, `mui/` | One skin per folder                               |
| `examples/demo/`                                           | Vite app with the five skins side by side         |
| `test/`                                                    | Behaviour tests and one smoke test per skin       |
| `scripts/`                                                 | Test runner, which bundles with esbuild first     |
| `types/`                                                   | Declaration of `*.module.css` for this repository |
| `docs/`                                                    | Images of this README                             |

Contributions are welcome: `CONTRIBUTING.md` has the rules CI enforces. Release history is in
`CHANGELOG.md`.

## License

MIT, see `LICENSE`.
