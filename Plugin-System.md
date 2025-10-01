
# Plugin System

The plugin system allows the DQM Webpage Frontend to be extended dynamically at runtime. Plugins provide new figure types (plots, tables, or other visual components) without modifying the core application code.

---

## Concept

* A **plugin** is a self-contained JavaScript bundle that exports a registration function.
* When the plugin is loaded, this function is executed with access to:

  * The **global figure registry**, so it can register new figures.
  * The **base classes** (`Figure`, `Plot`, `Table`, `StaticFigure`, `SettingTypes`).
* Once registered, these new figures become available in the **Sidebar** for adding to dashboards.
* Plugins are designed to be developed and published independently of the main repository.

---

## Example Plugin (Starting Point)

For new development, start from from cloning the minimal template repository:

**DQM_webpage_example_plugin**: [https://github.com/jaca230/DQM_webpage_example_plugin](https://github.com/jaca230/DQM_webpage_example_plugin)

It shows the recommended layout (`figures/`, `index.js`, `dist/`), simple plot/table/label examples, a Rollup build that emits both `.es.js` and `.iife.js`, and a clean `package.json` you can rename and version.

---

## Plugin Structure

A typical plugin repository looks like:

```
my-figure-plugin/
├── figures/               # Figure definitions (React classes/factories)
│   ├── MyPlot.jsx
│   ├── MyTable.jsx
│   └── MyLabel.jsx
├── dist/                  # Compiled bundles (auto-generated)
│   ├── plugin.es.js       # ES module bundle
│   └── plugin.iife.js     # IIFE bundle (eval/script loading)
├── index.js               # Plugin entry point
├── rollup.config.mjs      # Build configuration
├── package.json
└── README.md
```

**Key points:**

* Each figure is defined in `figures/` as a **factory function** that returns a class extending from a base figure (`Plot`, `Table`, etc.).
* `index.js` gathers these figures and registers them.
* Bundles in `dist/` are built using **Rollup** and published for use by the frontend.

---

## Factory Injection (Why factories, not raw classes?)

Factories let the host app **inject** its own base classes at runtime:

```js
// figures/MyPlot.jsx
export default function makeMyPlot({ Plot, SettingTypes }) {
  return class MyPlot extends Plot {
    static displayName = 'My Example Plot';
    static name = 'MyPlot';

    static get settingSchema() {
      return {
        ...super.settingSchema,
        dataUrl: {
          type: SettingTypes.STRING,
          default: 'http://localhost/api/my_data',
          label: 'Data URL',
          onChange: 'onUpdateTick',
        },
      };
    }

    initPlot(json) {
      return {
        data: [{ x: json.time || [], y: json.value || [], type: 'scatter', mode: 'lines' }],
        layout: { title: 'My Example Plot' },
      };
    }

    updatePlot(json) {
      return {
        data: [{ x: json.time || [], y: json.value || [], type: 'scatter', mode: 'lines' }],
        layout: undefined, // keep layout unchanged
      };
    }
  };
}
```

This avoids React/Plot base-class version drift and guarantees compatibility with the running frontend.

---

## Registration Function

```js
// The PluginLoader passes these base classes into every plugin:
//
// baseClasses = {
//   Plot: Plot,             // for Plotly-based figures
//   Table: Table,           // for tabular figures
//   Figure: Figure,         // base class with subscription logic
//   BaseFigure: BaseFigure, // lowest-level class with schema/settings
//   SettingTypes: SettingTypes, // enum of all supported setting types
// }
//
// When writing your plugin you can unpack whichever ones you need:
```

Each plugin must export a **default function** that receives `{ registry, baseClasses }`:

```js
import makeMyPlot from './figures/MyPlot.jsx';

export default function register({ registry, baseClasses }) {
  const { Plot, Table, Figure, BaseFigure, SettingTypes } = baseClasses;

  const MyPlot = makeMyPlot({ Plot, SettingTypes });

  // Register with the global figure registry
  registry.register(MyPlot.name, MyPlot);
}
```

If loaded via `eval` or `script` injection, the function must also be exposed globally:

```js
if (typeof window !== 'undefined') {
  window.PluginRegister = register;
}
```

---

## Example: Nalu Plots Plugin

The [`[[nalu_plots](https://chatgpt.com/g/g-p-68db845deeb0819182a71242b317c151-dqm-webpage/frontend_figure_plugins/nalu_plots)](https://chatgpt.com/g/g-p-68db845deeb0819182a71242b317c151-dqm-webpage/frontend_figure_plugins/nalu_plots)`](../frontend_figure_plugins/nalu_plots) plugin defines multiple figures, each built as a factory function:

* **`NaluIntegralHistogram`** – Histogram view of integrals from a channel.
* **`NaluTimingTable`** – Table of timing/throughput metrics.
* **`NaluTimingTicker`** – Multi-trace scrolling time series.
* **`NaluWaveformTraces`** – Raw waveform trace per channel.

Each file in `figures/` returns a figure class:

```js
// Example: figures/NaluIntegralHistogram.jsx
export default function makeNaluIntegralHistogram({ Plot, SettingTypes }) {
  return class NaluIntegralHistogram extends Plot {
    static displayName = 'Nalu Integral Histogram';
    static name = 'NaluIntegralHistogram';

    static get settingSchema() {
      return {
        ...super.settingSchema,
        selectedChannel: {
          type: SettingTypes.INT,
          default: 0,
          label: 'Channel #',
          onChange: 'onUpdateTick',
        },
        dataUrl: {
          type: SettingTypes.STRING,
          default: 'http://127.0.0.1:8000/api/json_path?...',
          label: 'Data URL',
          onChange: 'onUpdateTick',
          advanced: true,
        },
      };
    }

    initPlot(raw) {
      const trace = this.extractPlotData(raw);
      return { data: trace ? [trace] : [], layout: this.buildLayout(trace) };
    }

    updatePlot(raw) {
      const trace = this.extractPlotData(raw);
      return { data: trace ? [trace] : [], layout: undefined };
    }

    // Helper methods omitted…
  };
}
```

The `index.js` ties them together:

```js
import makeNaluIntegralHistogram from './figures/NaluIntegralHistogram.jsx';
import makeNaluTimingTable from './figures/NaluTimingTable.jsx';
import makeNaluTimingTicker from './figures/NaluTimingTicker.jsx';
import makeNaluWaveformTraces from './figures/NaluWaveformTraces.jsx';

export default function register({ registry, baseClasses }) {
  const { Plot, Table, SettingTypes } = baseClasses;

  registry.register(
    'NaluIntegralHistogram',
    makeNaluIntegralHistogram({ Plot, SettingTypes })
  );
  registry.register(
    'NaluTimingTable',
    makeNaluTimingTable({ Table, SettingTypes })
  );
  registry.register(
    'NaluTimingTicker',
    makeNaluTimingTicker({ Plot, SettingTypes })
  );
  registry.register(
    'NaluWaveformTraces',
    makeNaluWaveformTraces({ Plot, SettingTypes })
  );
}
```

---

## Building the Plugin

Plugins are compiled into distributable bundles using **Rollup**:

* **ES module (`.es.js`)**: Preferred, used for `ES` loading.
* **IIFE bundle (`.iife.js`)**: Used for `eval` or `script` loading.

Example build script in `package.json`:

```json
"scripts": {
  "build": "rollup -c"
}
```

Generated bundles are placed in `dist/`.

---

## Publishing Plugins

Once built, plugins are pushed to GitHub and served via CDN.

Example CDN URLs with jsDelivr:

* ES Module (Recommended):

  ```
  https://cdn.jsdelivr.net/gh/username/my-figure-plugin@v1.0.0/dist/plugin.es.js
  ```

* IIFE (Backup, uses eval which is outdated and unsafe):

  ```
  https://cdn.jsdelivr.net/gh/username/my-figure-plugin@v1.0.0/dist/plugin.iife.js
  ```

These URLs are then added through the **Plugin Registration Modal** in the frontend.

---

## Managing Plugins in the UI

Plugins can be controlled from the **Sidebar**:

* **Add Plugin**: Open the registration modal, provide URL, name, description.
* **Manage Plugins**: Load, remove, export, import, reset, or clear all.
* **Export Plugins**: Save plugin list as JSON.
* **Import Plugins**: Load plugins from JSON.
* **Reset Plugins**: Restore to `defaultPlugins.json`.
* **Clear Plugins**: Remove all plugins (figures remain available until reload).

Internally, plugin state is tracked by the `PluginManagementService`, which uses the `PluginLoader` to handle fetch, registration, errors, and fallbacks.

---

## Loading Methods

When loading a plugin, the frontend tries one of the following:

* **ES Module (`ES`)**: Create a blob URL, dynamically import the bundle, and call its default export.
* **Eval (`eval`)**: Evaluate the code and call the global `PluginRegister`.
* **Script (`script`)**: Inject the code as a `<script>` tag and access `PluginRegister`.
  **Note:** the **script** loading path is currently broken; prefer **ES** (recommended) or **eval** as a fallback.

If one method fails, the loader may fall back to another.

---