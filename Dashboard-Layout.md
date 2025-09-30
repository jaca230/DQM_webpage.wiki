
# Dashboard Layout

The **Dashboard** is the central interface of the DQM Webpage Frontend. It manages tabs, figures, and layout persistence using a modular set of managers and services.

---

## Tabs

* Tabs are managed by the **`TabManager`** (`src/components/Dashboard/TabManager.jsx`).
* They allow grouping figures by topic or experiment.
* Tabs can be **added**, **renamed**, and **deleted**.
* At least one tab must always exist.

---

## Figures

* Figures are defined and rendered by the **`FigureManager`** (`src/components/Dashboard/FigureManager.jsx`).
* A figure can be a plot, table, or any registered custom component.
* Each figure has:

  * a **title** (editable in place by double-clicking),
  * a **type** (plugin-defined),
  * and a **settings schema**.
* Settings are exposed through the figure’s settings menu, powered by the plugin system (`src/plugins/`).

---

## Grid Management

* The dashboard arranges figures using a **draggable, resizable grid** (implemented in `FigureGrid.jsx` / `FigureTile.jsx`).
* Actions:

  * Drag tiles to reposition figures.
  * Resize tiles using border handles.
  * Rotate or delete selected figures.
* Selected figures are highlighted for clarity.

---

## Layout Persistence

Persistence is handled by the **`StorageManager`** (`src/services/StorageManager.js`):

* Layout state is saved automatically and restored on reload.
* Operations:

  * **Export Layout** → save current layout as JSON.
  * **Import Layout** → load a previously saved JSON layout.
  * **Reset Layout** → restore the bundled default.
  * **Clear Layout** → remove all tabs and figures.

---

## Default Layout

* The default layout is defined in [src/resources/defaultLayout.json](../src/resources/defaultLayout.json). The server host should overwrite this so that clients will see the desired default layout on first connection.
* It specifies:
  * tab names and IDs,
  * figure definitions (type, ID, title, settings),
  * grid placement (position, width, height, rotation).
* This ensures new clients start with a working configuration even if no prior layout exists. Server hosts should set this file to an appropriate experiment-specific default.

---

## Plugin Integration

* Figures are extensible through the **plugin system** (`src/plugins/`).
* Plugins register new figure types with the **`PluginManagementService`** (`src/services/PluginManagementService.js`).
* This allows experiments to define custom visualizations (e.g. histograms, waveform plots, detector maps).

---

