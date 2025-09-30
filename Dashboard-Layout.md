# Dashboard Layout

The **Dashboard** is the central interface of the DQM Webpage Frontend. It organizes figures into tabs, arranges them in a grid, and persists the layout between sessions.

---

## Tabs

* Multiple tabs allow grouping figures by topic or experiment.
* Tabs can be **added**, **renamed**, and **deleted**.
* At least one tab must always exist.

---

## Figures

* Figures are visual components such as plots, tables, or custom figures.
* Each figure has a **title**, **settings**, and a defined **type**.
* Titles can be edited in place by double-clicking.
* Settings are accessible through the figure’s settings menu.

---

## Grid Management

Figures live in a **draggable, resizable grid**:

* Drag a figure tile to reposition it.
* Resize a figure by selecting it and adjusting handles on the border.
* Rotate figures if needed.
* Selected figures are highlighted and can be deleted from the grid.

---

## Layout Persistence

The dashboard automatically saves your current layout and restores it when the page is reloaded.

Additional layout operations:

* **Export Layout**: Save the current layout to a JSON file.
* **Import Layout**: Load a saved layout from JSON.
* **Reset Layout**: Restore the default layout.
* **Clear Layout**: Remove all tabs and figures.

---

## Default Layout Example

An example default layout is defined in [`defaultLayout.json`](../src/resources/defaultLayout.json).
This file specifies:

* Tab names and IDs.
* [Figures](./Figures) (type, ID, title, settings).
* Layout (position, width, height, rotation).

This ensures the app starts with a working configuration even if no prior layout is saved. This is the initial layout a client will see when connecting for the first time, and should be set accordingly by the server host.

---

## Next Steps

* See [Figures](./Figures) for details on available figure types.
* See [UI Tutorial](./UI-Tutorial) for a step-by-step guide to interacting with the dashboard.

