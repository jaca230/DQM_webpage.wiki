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
  * Transition between sync/async fetch modes.

* **`Table`** (extends `Figure`)
  Base class for tabular displays. Override `render()` with custom table logic.

* **`Plot`** (extends `Figure`)
  Wraps `react-plotly.js`. Provides:

  * `initPlot(data)` for initial layout/data.
  * `updatePlot(data)` for incremental updates.
  * Automatic revision control to keep Plotly interactive state (zoom/pan).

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

## Multi-Source Data and Syncing

Figures can subscribe to multiple coordinated data sources by overriding `getDataUrls()` in their class.

### How it works

* **Single source** → `Figure` uses `getDataUrl()` and subscribes with `DataFetchManager.subscribe(url, frequency, callback)`.
* **Multi source** → `Figure` uses `getDataUrls()` and subscribes with `DataFetchManager.subscribeMultiple(urls, frequency, callback)`.

The manager guarantees that:

* **Sync mode (`setMode('sync')`)** – All subscribers to a URL share a single fetch loop. Fetching occurs at the fastest required frequency. Callbacks are only triggered when all requested sources have data or errors, ensuring coordinated updates.
* **Async mode (`setMode('async')`)** – Each subscriber gets its own interval. More HTTP requests, but precise per-figure timing. Useful for independent update rates.

### Example: Multi-source Figure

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

In sync mode, both sources update together; in async mode, updates arrive independently.

---

## Local Registration

* Figures in `src/figures/` are auto-registered at startup by **FigureRegistry** (`src/services/FigureRegistry.js`).
* Each must export a default class with unique `name` and `displayName`.
* Plugins in `src/plugins/` can also contribute new figures via the **PluginManagementService**.

---

This reflects the current state of the system: `BaseFigure` as the strict settings foundation, `Figure` as the subscription layer, and `Table`/`Plot` as common visual specializations. Multi-source and sync/async behavior are built into the `DataFetchManager` and available transparently to all figures.

---
