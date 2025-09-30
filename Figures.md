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

## Sync vs Async Fetch Modes

The **`DataFetchManager`** supports two global modes, which apply to **all figures on a tab** (single-source and multi-source alike):

* **Sync mode (default)**

  * Each unique URL is fetched on a **shared interval**.
  * Interval is chosen as the fastest required update rate across subscribers.
  * Ensures coordinated updates — useful when multiple figures should refresh in lockstep.
  * Reduces HTTP load (one fetch per URL per interval).

* **Async mode**

  * Each subscriber manages its **own interval**.
  * Allows figures to update at precise individual rates.
  * Can generate more HTTP requests if multiple figures share the same URL.

Switching modes is global:

```js
dataFetchManager.setMode('sync');   // coordinated updates
dataFetchManager.setMode('async');  // independent updates
```

Use **sync** when figures on a tab should remain aligned in time (e.g. comparing related signals).
Use **async** when figures have independent needs or very different update frequencies.

By default there is a sync/desync toggle on the sidebar. Allowing the user to control this function. This may not be ideal in some use cases, as async mode can put unnecessary stress on the backend server (though, it can be argued it is the backend server's job to throttle clients like this).

---

## Local Registration

* Figures in `src/figures/` are auto-registered at startup by **FigureRegistry** (`src/services/FigureRegistry.js`).
* Each must export a default class with unique `name` and `displayName`.
* Plugins in `src/plugins/` can also contribute new figures via the **PluginManagementService**.

---

This structure makes it clear:

* **Multi-source figures** combine data from multiple URLs.
* **Sync/Async modes** control how all figures on a tab are updated and fetched.

---