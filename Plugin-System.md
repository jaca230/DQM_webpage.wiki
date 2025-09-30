# Plugin System

The **plugin system** allows the DQM Webpage Frontend to be extended dynamically at runtime. Plugins can provide new figure types without modifying the core application code.

---

## Concept

* A **plugin** is a JavaScript bundle (usually built with Rollup + Babel) that exports a registration function.
* When loaded, the plugin registers one or more figures with the global `FigureRegistry`.
* Plugins can be added, removed, imported, exported, and reset through the UI (Sidebar).

---

## Loading Methods

Plugins can be loaded using different strategies:

* **ES Module (`ES`)** – Load the bundle as a JavaScript module.
* **Eval (`eval`)** – Evaluate the bundle directly in the browser (requires global `PluginRegister`).
* **Script (`script`)** – Inject the bundle as a `<script>` tag (legacy, less reliable).

The recommended method is **ES Module**.

---

## Default Plugins

The app ships with a set of **default plugins** listed in [`[defaultPlugins.json](https://chatgpt.com/g/g-p-68db845deeb0819182a71242b317c151-dqm-webpage/src/resources/defaultPlugins.json)`](../src/resources/defaultPlugins.json).
These are loaded automatically at startup if `loadOnStartup: true`.

Example entry:

```json
{
  "id": "plugin_12345",
  "name": "Example Plugin",
  "url": "https://cdn.jsdelivr.net/gh/username/my-plugin@v1.0.0/dist/plugin.es.js",
  "description": "Custom figures",
  "loaded": false,
  "loadOnStartup": true,
  "loadMethod": "ES"
}
```

---

## Plugin Management

Plugins can be managed from the **Sidebar**:

* **Add Plugin** – Open the registration modal and provide a URL, name, and description.
* **Manage Plugins** – Open the management modal to load, remove, reset, export, or import plugins.
* **Export Plugins** – Save the current plugin list to JSON.
* **Import Plugins** – Load plugins from a JSON file.
* **Reset Plugins** – Restore the defaults from `defaultPlugins.json`.
* **Clear Plugins** – Remove all plugins (figures remain available until page reload).

---

## Registration Function

A plugin must export a **default function** that takes two arguments:

* `registry` – The global figure registry.
* `baseClasses` – Core classes available to extend (`Figure`, `Plot`, `Table`, `StaticFigure`, `SettingTypes`).

Example `index.js` inside a plugin:

```js
import makeMyPlot from './figures/MyPlot.jsx';

export default function register({ registry, baseClasses }) {
  const { Plot, SettingTypes } = baseClasses;
  const MyPlot = makeMyPlot({ Plot, SettingTypes });

  registry.register(MyPlot.name, MyPlot);
}
```

If using the `eval` or `script` method, the function must also be exposed globally:

```js
if (typeof window !== 'undefined') {
  window.PluginRegister = register;
}
```

---

## Building a Plugin

Typical workflow:

1. **Scaffold a project**
   Initialize with npm or clone an example plugin repo.

2. **Write figure factories**
   Each figure is a function returning a class that extends from a base figure.

3. **Create an index.js**
   Register all figures with the global registry.

4. **Configure Rollup**
   Build IIFE and ES module bundles.

5. **Publish**
   Push to GitHub and serve via jsDelivr (e.g. `https://cdn.jsdelivr.net/gh/user/repo@v1/dist/plugin.es.js`).

---

## Example Plugin Repo

See the example plugin:
[**[DQM_webpage_nalu_plots_plugin](https://github.com/jaca230/DQM_webpage_nalu_plots_plugin)**](https://github.com/jaca230/DQM_webpage_nalu_plots_plugin)

This demonstrates multiple figures, build configuration, and proper registration.

---

## Summary

* Plugins extend the frontend with new figures at runtime.
* Managed via Sidebar UI (add, load, reset, export/import).
* Built with Rollup + Babel and published to a CDN.
* Register figures using the provided base classes.

---
