
# UI Tutorial

This page walks through the **core UI interactions** of the DQM Webpage frontend. Each step is illustrated with GIFs and screenshots.

You can follow along within the [demo here](https://jaca230.github.io/DQM_webpage/).

---

## Launch the Dashboard

See [building and installing page](./Building-And-Installing) for details on how to start a development server or make a production build for webserver hosting.

<img alt="e8f7728f28a512faa3047de6749003aa" src="https://github.com/user-attachments/assets/67ca7c21-1f0d-4ba5-8554-2b6b9acabee6" />


---

## Collapse / Expand the Sidebar

The Sidebar on the left can be toggled to give more space to the dashboard grid.

* Click the collapse/expand icon at the top of the Sidebar.
* When collapsed, only figures should remain.

![ezgif-6cd99fc24338eb](https://github.com/user-attachments/assets/64e59201-9983-4308-8d66-689a0eba1f3a)


---

## Add a Figure from the Dropdown
 
* A dropdown menu will list all available figure types (Plots, Tables, Labels, etc.). You can type to query from the list and select a figure.
* In the Sidebar, click **Add Figure**.
* The figure should appear in the top leftmost available space.

![ezgif-62bebeaddfe725](https://github.com/user-attachments/assets/ffd938af-e8a7-4ea4-bced-b66ed95bfe25)


---

## Drag & Resize a Figure Tile

Figures live inside **tiles** that can be arranged freely.

* Click and drag a tile using the move handle to reposition it in the grid.
* Drag the tile edges/corners to resize it.

![ezgif-60a4f124d48bd0](https://github.com/user-attachments/assets/b01506c9-4ab3-44ba-ab21-3410a19a28be)


---

## Edit a Figure Title

Every tile has a title bar. To rename a figure:

* Double-click the title.
* Type a new name.
* Press Enter to save.

![ezgif-66340a20210e2d](https://github.com/user-attachments/assets/e57784e1-3de3-46b1-81d6-deb39633ab9a)

---

## Open Figure Settings

Each figure has customizable settings (data URLs, channel numbers, styles, etc.).

* Click the gear icon in the top left of a figure to open the **SettingsMenu**.
* Change settings and click Apply.

![ezgif-65ad84e983fdc5](https://github.com/user-attachments/assets/0caceae3-4625-4532-9349-5f1c74d08dcf)


---

## Delete a Figure

Each figure can be deleted.

* Click the gear icon in the top left of a figure to open the **SettingsMenu**.
* Click the delete button in the bottom right.

![ezgif-2b8aea0e2fa5ae](https://github.com/user-attachments/assets/826fb0ba-0705-425a-9a49-1e9a05059fbe)

---

## Create or Delete Tabs

The dashboard supports multiple tabs, managed by the **TabsBar** at the top.

* To create a new tab: click the **+** button.
* To rename a tab: double-click its name.
* To delete a tab: click the **x** on that tab.

![ezgif-7dc0d94d292890](https://github.com/user-attachments/assets/f5a0235e-2aed-45ac-b1a0-3a37c3bcdc9c)

---

## Export a Tab

Tabs can be exported individually to share or reuse layouts.

* Click **Manage Layout** on the sidebar.
* In the pop-up modal, under **Current Tab Actions** click **Export Current Tab**.
* A JSON file will begin downloading, this file can be shared with other webpage users and imported.

![ezgif-7f034a9cf9c405](https://github.com/user-attachments/assets/6c8bd6d8-1683-4443-9f14-5c653940720d)

---

## Import a Tab

Previously exported tabs can be re-imported.

* Click **Manage Layout** on the sidebar.
* In the pop-up modal, under **Current Tab Actions** click **Import Current Tab**.
* A file explorer window should appear; select and open appropriate tab JSON file.
* A new tab should appear with the data specified by the imported JSON file.

![ezgif-7215dfa1af777c](https://github.com/user-attachments/assets/f59d2e00-67ed-47f6-94c3-5b816abe3b05)

---

## Export Layout

The **entire dashboard layout** (all tabs, figures, and positions) can be exported.

* Click **Manage Layout** on the sidebar.
* In the pop-up modal, under **Layout Actions** click **Export Layout**.
* A JSON file will begin downloading, this file can be shared with other webpage users and imported.

![ezgif-7b6b70ad3d9430](https://github.com/user-attachments/assets/e1edfe74-5911-437c-81a4-f1e034bf7966)

---

## Import Layout

You can import a saved or shared layout file to restore the dashboard.

* Click **Manage Layout** on the sidebar.
* In the pop-up modal, under **Layout Actions** click **Import Layout**.
* A file explorer window should appear; select and open appropriate layout JSON file.
* A new layout should appear with the data specified by the imported JSON file.

![ezgif-7b27c79b0cbcb9](https://github.com/user-attachments/assets/5c1dcec1-8ea8-4103-9e66-4872c1bbc8a5)

---

## Reset Layout to Default

If you want to clear your changes and start fresh:

* Click **Manage Layout** on the sidebar.
* In the pop-up modal, under **Layout Actions** click **Reset to Default**.
* The layout that appears is dependent on the default layout specified by the host. See the [default layout info page](./Dashboard-Layout#default-layout)

![ezgif-7b971dbc34b348](https://github.com/user-attachments/assets/9c327cd9-0763-463f-bd0a-b76c550e0b11)

---

## Add a Plugin

Plugins extend the available figure types. To add a plugin:

* Click **Add Plugin**.
* Paste the plugin’s CDN URL (ES bundle recommended). The [plugin system page](./Plugin-System) gives more information on what this URL should look like.
* Optionally add a description and select load methods.

![ezgif-72ea0ee1a7eb2c](https://github.com/user-attachments/assets/ef1bdf54-c92d-4e9d-b04c-2732f5a5b6a0)

---

## Export Plugin List

You can export the current list of plugins (with their URLs and metadata) as a JSON file.

* Click **Manage Plugins**.
* Under **Plugin Actions** click **Export Plugins**.
* A JSON file will begin downloading, this file can be shared with other webpage users and imported.

![ezgif-7f15b6823c741f](https://github.com/user-attachments/assets/c158105c-f3de-4c63-a949-75c3de9d7a59)

---

## Import Plugin List

You can re-import a plugin list JSON file to restore a previous setup.

* Click **Manage Plugins**.
* Under **Plugin Actions** click **Import Plugins**.
* A new plugin list should appear with the data specified by the imported JSON file.

![ezgif-768dee7448fb4e](https://github.com/user-attachments/assets/3da59bba-fb1a-4d51-8305-0c2d323183fc)

---

## Remove a Plugin

To unload a plugin:

* Click **Manage Plugins**.
* Under **Installed Plugins** click **Remove** in the top left of plugin you wish to remove.
* The plugin will no longer be loaded. You will need to refresh to see the results of the removal.
* NOTE: Figures from this plugin that were already placed will remain. But will stop working properly on refresh.

![ezgif-2ca2d68cfbab4e](https://github.com/user-attachments/assets/47d3dcf9-33c0-498e-b980-710041b9159e)

---

## Reset Plugins to Default

You can restore the default plugin set shipped with the DQM Webpage:

* Click **Manage Plugins**.
* Under **Plugin Actions** click **Reset to Default**.
* The plugin list that appears is dependent on the default plugin list specified by the host. See the [default plugins info page](./Plugin-System#default-plugins).
* NOTE: Figures from this plugin that were already placed will remain. But will stop working properly on refresh.

![ezgif-29405732970d2a](https://github.com/user-attachments/assets/1fa3eca5-3e80-4764-8adc-6adc5f93bba0)


---

