# Blueprint Playground

A grid sandbox for building signal, energy and item-flow machines. Vanilla HTML/CSS/JS, no dependencies, no build step, works offline: open `index.html`.

Everything autosaves to `localStorage`. Export / import blueprints as JSON from the menu.

## Layout

```
index.html            page shell; script order = load order
css/                  tokens (design system) · base · components · layout
js/core/              util, registry, icons, storage, commands, theme, item base, world
js/systems/           signal · flow (energy) · items · logic hooks
js/render/            draw kit, camera, renderer
js/items/             one file per placeable item
js/tools/             tool base + interact / place / link / erase + manager
js/ui/                toast, tooltip, hotbar, library, settings, help, menu
js/examples.js        example blueprints
js/input.js, app.js   input controller, app shell
tests/                sim.test.js (node), browser.py (Playwright)
```

## How to extend

**New item** — create `js/items/my-item.js`, add one `<script>` tag in `index.html` (its position is its place in the dock):

```js
class Lamp extends BP.GridItem {
  static typeId = 'lamp';
  static displayName = 'Lamp';
  static icon = 'generator';          // any key in BP.icons
  static category = 'signal';         // any registered category
  static description = 'Lights up when it receives a signal.';
  static settings = [                 // settings dialog + save format, automatically
    { key: 'threshold', label: 'Threshold', type: 'number', min: 1, integer: true, default: 1 },
  ];
  constructor(x, y, id) { super(x, y, id); this.lit = false; }
  createPorts() {
    return [{ unit: 'signal', mode: 'consumer', receive: (level) => { this.lit = level >= this.threshold; } }];
  }
  draw(r) { const t = BP.draw.tile(r, this, { glow: this.lit }); /* ... */ }
}
BP.registry.registerItem(Lamp);
```

The place tool, dock slot, library card, tooltip (`getInfo()`), settings dialog, save/load and undo all appear with no further wiring.

**Ports are the contract.** Items never reference other item classes; they expose ports and systems connect them.

| unit | modes |
|---|---|
| `signal` | `source`, `transport`, `consumer` |
| `energy` | `source`, `storage`, `consumer`, `transport` |
| `items` | `producer` (`stock()`, `extract(type,n)`), `storage` (`accepts`, `space`, `insert`, `balance`), `transport` (`accepts`, `route`, `advance`, token bucket) |

**New resource** — subclass `BP.FlowSystem`, set `static unit = 'water'` and `static order`, and register it with `BP.registry.registerSystem`. Items that expose `water` ports now flow.

**New system** — subclass `BP.System`, implement `update(dt)`, register it. Run order comes from `static order` (10 signal, 20 item update, 30 energy, 40 late update, 50 items).

**New tool** — subclass `BP.Tool`, register with `BP.registry.registerTool`. Keep item **ids** between events (undo rebuilds item objects).

**New action / shortcut** — `app.commands.register({ id, label, keys: ['mod+k'], run })`. Add `data-command="id"` to any button. The Help dialog updates itself.

**New category / colours** — `BP.registry.registerCategory({ id, label, hue })`. Light/dark colour families are generated; canvas and DOM use the same ones (`--cat-<id>`).

**New icon** — `BP.icons.register(name, { stroke: [...pathData], fill: [...] })`. One definition is used by the DOM and the canvas.

**Save format changes** — bump `BP.SAVE_VERSION` and add `BP.migrations[oldVersion]` in `js/core/storage.js`.

## Controls

Click: use tool · drag: paint / erase · double-click: item settings · scroll: zoom · Space+drag or middle-drag: pan · right-click: cancel.
`1-9,0` dock · `V` interact · `L` link · `X` erase · `B` library · `P` pause · `T` theme · `F` fit · `Ctrl+Z / Ctrl+Shift+Z` undo / redo · `Ctrl+S` export · `?` help.

## Tests

```
node tests/sim.test.js        # engine: simulation, undo, links, save/load, drawing
python3 tests/browser.py      # needs Playwright + Chrome
```


## Item pipes and storage

- **Per-side modes.** Every item pipe has four arms (up/right/down/left), each *closed*, *input* or *output*. That gives straights, corners (up→right, right→up …), splitters, mergers and junctions. A pipe set to `crossing` sends items straight through, so two lines can intersect.
- **Auto direction.** Placing a pipe reads its neighbours (sources become inputs, sinks become outputs, other pipes are matched) and the drag direction; dragging around a corner bends the previous pipe too.
- **Editing.** Click an arm to cycle closed → input → output. Click the centre to rotate (Shift = counter-clockwise). Alt+click the centre toggles crossing. Each edit is one undo step.
- **Storages** are sources and sinks. They push items into adjacent pipes (`output`, `outputSpeed`) and adjacent storages level their fill ratio (`share`) without ping-pong.
- Old saves using `inputSide`/`outputSide` still load and are converted.
