# DQM Webpage Frontend Wiki

![DQM_webpage_example_view](https://github.com/user-attachments/assets/9e46d746-8418-4376-8e95-abaebe54bfb2)

Welcome to the **DQM Webpage Frontend** documentation. This wiki explains how to install, configure, extend, and use the dashboard for **dynamic data quality monitoring (DQM)**.

The system is a **React-based frontend** that connects to backend APIs (e.g., [ZMQSUB-to-FastAPI](https://github.com/jaca230/ZMQSUB_to_FastAPI)) to visualize live data streams with customizable plots, tables, and layouts.

---

## Getting Started

Learn how to install dependencies, run a development server, and deploy the frontend for production.
[Getting Started Guide](./Getting-Started)

---

## 🖥 Dashboard

The dashboard is the main interface:

* **Tabs** organize figures into groups.
* **Figures** render plots, tables, or labels.
* **Grid Management** supports drag, resize, rotate, and delete.
* **Persistence** saves layouts in browser local storage.

[Dashboard Layout](./Dashboard-Layout)

---

## Figures

Figures are the core visual elements. They can be static or dynamic, single-source or multi-source.

Topics covered:

* Base class hierarchy (`BaseFigure`, `Figure`, `Table`, `Plot`).
* Example figures (labels, static sine plots, tables, waveforms, histograms).
* How to extend and register custom figures.
* Data fetching strategies (`sync` vs `async` mode).

[Figures](./Figures)

---

## Plugin System

The plugin system allows you to extend the frontend without touching core code.

* Plugins register new figure types dynamically.
* Built as standalone JS bundles (via Rollup + Babel).
* Loadable via CDN URLs in the UI.

Includes tutorials for:

* Building your own plugin project.
* Registering figure factories.
* Publishing and loading plugins.

[Plugin System](./Plugin-System)

---

## 🛠 UI Tutorial

Step-by-step walkthrough of the frontend UI with GIFs/screenshots:

* Launching the dashboard.
* Collapsing/expanding the sidebar.
* Adding, renaming, resizing, and deleting figures.
* Creating, renaming, deleting, importing, and exporting tabs.
* Exporting/importing/resetting entire layouts.
* Managing plugins (add, remove, reset).

[UI Tutorial](./UI-Tutorial)

---

## Additional Resources

* [Example Plugin Repository](https://github.com/jaca230/DQM_webpage_example_plugin) – minimal template.
* [Nalu Plots Plugin](https://github.com/jaca230/DQM_webpage_nalu_plots_plugin) – real experiment figures.
* [FastAPI Backend](https://github.com/jaca230/ZMQSUB_to_FastAPI) – example backend for live data endpoints.

---

## License

MIT License — see [[LICENSE](https://chatgpt.com/LICENSE)](../LICENSE).

