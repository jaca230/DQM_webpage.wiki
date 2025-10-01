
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

The [nalu_plots](https://github.com/jaca230/DQM_webpage_nalu_plots_plugin) plugin defines multiple figures, each built as a factory function:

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

## Default Plugins

* The set of **default plugins** is defined in `src/resources/defaultPlugins.json`.
* This file lists plugin URLs and metadata that are automatically loaded when the dashboard first starts.
* Like the default layout, this ensures every new client begins with a working set of figures without manual configuration.
* Operations available in the UI (via the Plugin Management Modal):
  * **Reset to Default** → reload the default plugin list from `defaultPlugins.json`.
* The easiest way to generate this list is to use the UI to create a list of plugins, then export that list.

Server hosts should configure `defaultPlugins.json` to point to stable, versioned plugin bundles (e.g., via jsDelivr URLs with tagged releases) so that dashboards always start with the correct figure types for the experiment.

---

# Step-by-Step: Building Your Own Plugin

This tutorial shows how to create a new plugin from scratch, package it with Rollup, and load it into the DQM Webpage frontend.




## 0. Quick Development (No Plugin Needed)

For **rapid iteration or hotfixes**, you don’t need to build a plugin at all:

1. Start the DQM Webpage dev server:

   ```bash
   cd DQM_webpage/frontend
   npm start
   ```

   This launches the dashboard with hot reload.

2. Add a new `.jsx` class directly into `frontend/src/figures/`.

   Example: `src/figures/MyQuickPlot.jsx`.

3. Any figure placed in this folder is **auto-registered** at startup and will appear in the **figure dropdown** in the Sidebar.

This approach is ideal for **fast debugging or prototyping**. Once the figure design stabilizes, you can migrate it into a standalone plugin for reuse, sharing, or versioning. This migration is often as simple as copying the class and making it the returned class of the figure factory function in your plugin. See the [Figures](./Figures) page for more information on making a new figure.

---

## 1. Prerequisites

* **Node.js** ≥ 16 and **npm** ≥ 8 installed

  ```bash
  node -v
  npm -v
  ```
* Optional: Basic familiarity with React/JSX
* Optional: Basic knowledge of [Plotly.js](https://plotly.com/javascript/) for building custom plots

---

## 2. Set Up a Plugin Project

You can either start from the template repo or create your own:

* **Option A (recommended): clone the example repo**

  ```bash
  git clone https://github.com/jaca230/DQM_webpage_example_plugin.git my-figure-plugin
  cd my-figure-plugin
  rm -rf .git   # remove history
  npm install
  ```

* **Option B: initialize from scratch**

  ```bash
  mkdir my-figure-plugin
  cd my-figure-plugin
  npm init -y
  npm install react react-dom
  npm install --save-dev rollup @babel/core @babel/preset-env @babel/preset-react \
    @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-babel
  ```

---

## 3. Project Structure

A plugin repo should look like:

```
my-figure-plugin/
├── figures/               # Figure factories (React classes)
│   ├── MyPlot.jsx
│   ├── MyTable.jsx
│   └── MyLabel.jsx
├── dist/                  # Compiled bundles (generated)
├── index.js               # Plugin registration entrypoint
├── rollup.config.mjs      # Build config
├── package.json
└── README.md
```

where the figures can be replaced/repurposed to be your custom plugin figures.

---

## 4. Write a Figure Factory

Figures are defined as factory functions that receive `baseClasses` from the DQM frontend. Example: `figures/MyPlot.jsx`

```jsx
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
        layout: undefined,
      };
    }
  };
}
```

---

## 5. Register Figures

In `index.js`, register your factories with the global registry:

```js
import makeMyPlot from './figures/MyPlot.jsx';
import makeMyTable from './figures/MyTable.jsx';

export default function register({ registry, baseClasses }) {
  const { Plot, Table, Figure, BaseFigure, SettingTypes } = baseClasses;

  registry.register('MyPlot', makeMyPlot({ Plot, SettingTypes }));
  registry.register('MyTable', makeMyTable({ Table, SettingTypes }));
}

// Required for eval/script loading fallback
if (typeof window !== 'undefined') {
  window.PluginRegister = register;
}
```

---

## 6. Build Bundles

Create `rollup.config.mjs`:

```js
import resolve from '@rollup/plugin-node-resolve';
import commonjs from '@rollup/plugin-commonjs';
import babel from '@rollup/plugin-babel';

const plugins = [
  resolve(),
  commonjs(),
  babel({
    babelHelpers: 'bundled',
    presets: ['@babel/preset-env', '@babel/preset-react'],
    exclude: 'node_modules/**',
  }),
];

export default [
  {
    input: 'index.js',
    output: { file: 'dist/plugin.iife.js', format: 'iife', name: 'PluginRegister' },
    external: ['react', 'react-dom'],
    globals: { react: 'React', 'react-dom': 'ReactDOM' },
    plugins,
  },
  {
    input: 'index.js',
    output: { file: 'dist/plugin.es.js', format: 'es' },
    external: ['react', 'react-dom'],
    plugins,
  },
];
```

Build with:

```bash
npm run build
```

---

## 7. Publish to GitHub

```bash
git init
git add .
git commit -m "Initial plugin"
git remote add origin https://github.com/yourusername/my-figure-plugin.git
git push -u origin main
```

Optional: tag a version for CDN stability:

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## 8. Load Plugin in DQM Webpage

Use the **Plugin Management Modal** in the frontend to add your bundle via jsDelivr:

* Development (latest main):

  ```
  https://cdn.jsdelivr.net/gh/yourusername/my-figure-plugin@main/dist/plugin.es.js
  ```
* Production (recommended, pinned tag):

  ```
  https://cdn.jsdelivr.net/gh/yourusername/my-figure-plugin@v1.0.0/dist/plugin.es.js
  ```

Figures from your plugin (`MyPlot`, `MyTable`, etc.) will now appear in the Sidebar.

---

## 9. Tips

* **Use semantic versioning** in `package.json` (`1.0.0`, `1.1.0`, etc.) to track releases.
* **Prefer ES module loading**; eval fallback works, but script loading is currently broken.
* **Keep factories small** — put parsing helpers in separate functions for readability.
* **Debug with console logs** inside your factories to verify data flow.

---

## For a complete working reference, see:

* [DQM_webpage_example_plugin](https://github.com/jaca230/DQM_webpage_example_plugin) – minimal template
* [DQM_webpage_nalu_plots_plugin](https://github.com/jaca230/DQM_webpage_nalu_plots_plugin) – real experiment figures

