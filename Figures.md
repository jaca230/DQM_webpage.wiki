# Figures

Figures are the core visual components of the DQM Webpage Frontend. They render plots, tables, or textual elements, support configurable settings, and update dynamically from backend data sources.

---

## Class Hierarchy

Figures are implemented in `src/figures/` with the following layered design:

* **`BaseFigure`**
  React base class. Provides:

  * Schema definition and application (`settingSchema`).
  * Type-aware coercion and equality (`coerceValue`, `isEqual`).
  * Automatic correction of invalid settings.
  * Serialization (`toJSON`).

* **`Figure`** (extends `BaseFigure`)
  Adds subscription logic to the `DataFetchManager`. Handles:

  * Single-source (`getDataUrl`) and multi-source (`getDataUrls`) data streams.
  * Automatic polling based on `updateFrequency`.
  * Error handling and retry buttons.

* **`Table`** (extends `Figure`)
  Base class for tabular displays. Override `render()` with custom table logic.

* **`Plot`** (extends `Figure`)
  Wraps `react-plotly.js`. Provides:

  * `initPlot(data)` for initial layout/data.
  * `updatePlot(data)` for incremental updates.
  * Automatic revision control to preserve interactive state (zoom/pan).

* **Custom Figures**
  Extend one of the above to create specialized components (e.g. `Label`, waveform traces, histograms).

---

## Lifecycle

Every figure follows the React lifecycle with settings validation and data subscription:

1. **Constructor** – assigns ID, title, settings, and initializes state.
2. **componentDidMount** – subscribes to data sources via `DataFetchManager`.
3. **componentDidUpdate** – validates/corrects settings, checks for changed URLs or update frequency, resubscribes if needed.
4. **componentWillUnmount** – unsubscribes from all data sources.
5. **render** – produces the UI (text, table, Plotly plot, etc.).

Update timing is controlled by the `updateFrequency` setting (in seconds).

---

## Settings System

Figures define settings using a schema with `SettingTypes` (`INT`, `NUMBER`, `STRING`, `BOOLEAN`, `ARRAY`, `OBJECT`, `COLOR`).

Example schema:

```js
static get settingSchema() {
  return {
    text: {
      type: SettingTypes.STRING,
      default: 'Hello world',
      label: 'Label Text',
      onChange: 'onTextUpdate',
    },
    fontSize: {
      type: SettingTypes.NUMBER,
      default: 16,
      label: 'Font Size (px)',
      onChange: 'onStyleUpdate',
    },
    color: {
      type: SettingTypes.COLOR,
      default: 'rgba(0,0,0,1)',
      label: 'Text Color',
      onChange: 'onStyleUpdate',
    },
  };
}
```

The **SettingsMenu** automatically builds UI controls from these definitions.
`BaseFigure` ensures invalid inputs are coerced into valid defaults.

---

## Example: Label Figure

Minimal editable text component extending `BaseFigure`:

```jsx
import BaseFigure from './BaseFigure.jsx';
import SettingTypes from '../enums/SettingTypes.js';

export default class Label extends BaseFigure {
  static displayName = 'Label';
  static name = 'Label';

  static get settingSchema() {
    return {
      text: {
        type: SettingTypes.STRING,
        default: 'Click to edit label...',
        label: 'Label Text',
        onChange: 'onTextUpdate',
      },
      fontSize: {
        type: SettingTypes.NUMBER,
        default: 16,
        label: 'Font Size (px)',
        onChange: 'onStyleUpdate',
      },
    };
  }

  render() {
    return (
      <div style={{ fontSize: this.settings.fontSize }}>
        {this.settings.text}
      </div>
    );
  }
}
```

---

## Example: Table Figure

Custom table extending `Table`:

```jsx
import Table from './Table';

export default class SimpleTable extends Table {
  static displayName = 'Simple Table';
  static name = 'SimpleTable';

  render() {
    const rows = [
      ['ID', 'Value'],
      [1, 42],
      [2, 73],
    ];

    return (
      <table>
        <tbody>
          {rows.map((row, i) => (
            <tr key={i}>
              {row.map((cell, j) => <td key={j}>{cell}</td>)}
            </tr>
          ))}
        </tbody>
      </table>
    );
  }
}
```

---

## Example: Plot Figure

Plotly-based figure extending `Plot`:

```jsx
import Plot from './Plot';

export default class SinePlot extends Plot {
  static displayName = 'Sine Plot';
  static name = 'SinePlot';

  initPlot() {
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(val => Math.sin(val));
    return {
      data: [{ x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }],
      layout: { title: 'Sine Wave', xaxis: { title: 'X' }, yaxis: { title: 'sin(X)' } },
    };
  }

  updatePlot() {
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(val => Math.sin(val + Date.now() / 1000));
    return {
      data: [{ x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }],
      layout: undefined, // preserve layout
    };
  }
}
```

---

## Multi-Source Figures

Some figures need to combine multiple backend sources into a single visualization.
To enable this, override `getDataUrls()` instead of `getDataUrl()`:

* **Single source** → `Figure` uses `subscribe(url, ...)`.
* **Multi source** → `Figure` uses `subscribeMultiple([urls], ...)`.

The manager delivers a `dataMap` (URL → data) and `errorMap` (URL → error). The figure can then decide how to combine them.

### Example: Multi-Source Plot

```jsx
import Plot from './Plot';

export default class DualSourcePlot extends Plot {
  static displayName = 'Dual Source Plot';
  static name = 'DualSourcePlot';

  getDataUrls() {
    return [
      'http://localhost/api/data/source1',
      'http://localhost/api/data/source2'
    ];
  }

  onMultiDataReceived(dataMap) {
    const x = dataMap['http://localhost/api/data/source1']?.x || [];
    const y = dataMap['http://localhost/api/data/source2']?.y || [];
    this.setState({
      data: [{ x, y, type: 'scatter', mode: 'lines+markers' }],
      layout: { title: 'Dual Source Sync Plot' },
      revision: this.state.revision + 1,
    });
  }
}
```

---

Here’s a rewritten section that explains **fetching/updating** as a whole, with the right emphasis:

---

## Data Fetching and Updates

All figures get their data from the **`DataFetchManager`**, which handles subscriptions, caching, error handling, and refresh intervals. How much of this you need to deal with depends on which base class you extend:

* **Simple plots (`Plot`)**

  * Subclasses only need to implement `initPlot(data)` (first render) and `updatePlot(data)` (subsequent updates).
  * The `Figure` base class (which `Plot` extends) automatically manages data subscriptions, refresh intervals, error states, and retries.
  * Most figures can stop here — the fetching machinery is abstracted away.

* **Custom/complex figures (`Figure`)**

  * If you extend directly from `Figure`, you may need to handle the update callbacks yourself (`onDataReceived`, `onMultiDataReceived`, `onDataError`, etc.).
  * This gives full control when a visualization needs to coordinate multiple sources, synchronize streams, or manage unusual data flow.

---

### How Fetching Works

1. **Subscription**

   * Figures subscribe to one or more URLs with a requested `updateFrequency`.
   * `DataFetchManager` tracks all subscribers and the URLs they depend on.

2. **Caching**

   * Each URL keeps a cache of the last response (data or error).
   * New figures get an immediate callback if cached data exists.

3. **Intervals**

   * The manager sets timers to fetch URLs at the required cadence.
   * Interval strategy depends on the global fetch mode (sync vs async).

4. **Callbacks**

   * Data or errors are pushed back into each figure via `onDataReceived` (single source) or `onMultiDataReceived` (multi source).
   * Figures decide how to render or combine that data.

5. **Force Updates**

   * Figures can call `refreshData()` to bypass the interval and fetch immediately.

---

### Sync vs Async Modes

The fetch manager supports two global scheduling strategies:

* **Sync Mode (default)**

  * Each unique URL is fetched on **one shared interval**.
  * Interval = the fastest requested update rate across all subscribers.
  * Ensures coordinated updates when multiple figures depend on the same data.
  * Reduces backend load (one request per URL per interval).
  * Some figures may receive updates more often than they asked for.

* **Async Mode**

  * Each subscriber runs its **own interval**, even if URLs overlap.
  * Figures update exactly at their requested frequency.
  * Backend sees more requests if many figures share the same URL.
  * Figures refresh independently and may appear slightly out of phase.

Switching is global:

```js
dataFetchManager.setMode('sync');   // coordinated updates
dataFetchManager.setMode('async');  // independent updates
```

By default, a **sync/desync toggle** is available in the sidebar. Async mode is powerful for testing or unusual workflows, but can put extra load on the backend.

---

## Local Registration

* Figures in `src/figures/` are auto-registered at startup by **FigureRegistry** (`src/services/FigureRegistry.js`).
* Each must export a default class with unique `name` and `displayName`.
* Plugins in `src/plugins/` can also contribute new figures via the **PluginManagementService**.

---