# Figures

Figures are the **core visual components** of the DQM Webpage Frontend. They render plots, tables, or textual elements, support configurable settings, and update dynamically from backend data sources.

---

## Class Hierarchy

Figures live in `src/figures/` and follow a layered design:

* **`BaseFigure`**
  Provides schema + settings logic, validation, and serialization.

* **`Figure`** (extends `BaseFigure`)
  Adds subscription logic to the **DataFetchManager** for single or multi-source data.

* **`Table`** (extends `Figure`)
  Specializes for tabular data.

* **`Plot`** (extends `Figure`)
  Wraps **`react-plotly.js`** for plots, with built-in revision control.

---

## Examples

### 1. BaseFigure Extension (Label)

```jsx
import React from 'react';
import BaseFigure from './BaseFigure.jsx';
import SettingTypes from '../enums/SettingTypes.js';

export default class Label extends BaseFigure {
  // Human-readable and internal registry names
  static displayName = 'Label';
  static name = 'Label';

  // Settings schema: defines editable properties (with types and defaults)
  static get settingSchema() {
    return {
      text: { type: SettingTypes.STRING, default: 'Click to edit label...', label: 'Label Text' },
      fontSize: { type: SettingTypes.NUMBER, default: 16, label: 'Font Size (px)' },
    };
  }

  // Render uses the coerced/validated settings
  render() {
    return (
      <div style={{ fontSize: this.settings.fontSize }}>
        {this.settings.text}
      </div>
    );
  }
}
```

**What this shows:**

* How to extend `BaseFigure` directly.
* How to define a schema (`text`, `fontSize`).
* How to render settings without backend data.

---

### 2. Table Extension (no backend source)

```jsx
import Table from './Table';

export default class SimpleTable extends Table {
  static displayName = 'Simple Table';
  static name = 'SimpleTable';

  // Disable data fetching: this table is static
  getDataUrl() { return 'None'; }

  // Render generates rows directly (no backend input)
  render() {
    const rows = [['ID', 'Value'], [1, 42], [2, 73]];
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

**What this shows:**

* How to extend `Table`.
* How to disable fetching (`getDataUrl → 'None'`).
* How to build a minimal table UI.

---

### 3. Plot Extension (no backend source)

```jsx
import Plot from './Plot';

export default class SinePlot extends Plot {
  static displayName = 'Sine Plot';
  static name = 'SinePlot';

  // No backend data: generate internally
  getDataUrl() { return 'None'; }

  // First render: static sine curve
  initPlot() {
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(v => Math.sin(v));
    return {
      data: [{ x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }],
      layout: { title: 'Sine Wave', xaxis: { title: 'X' }, yaxis: { title: 'sin(X)' } },
    };
  }

  // Subsequent updates: sine wave that shifts over time
  updatePlot() {
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(v => Math.sin(v + Date.now() / 1000));
    return { data: [{ x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }] };
  }
}
```

**What this shows:**

* How to extend `Plot`.
* `initPlot` for first render, `updatePlot` for animation.
* How to disable fetching (`getDataUrl → 'None'`).

---

### 4. Plot Extension (single backend source)

```jsx
import Plot from './Plot';
import SettingTypes from '../enums/SettingTypes.js';

export default class NaluWaveformTraces extends Plot {
  static displayName = 'Nalu Waveform Traces';
  static name = 'NaluWaveformTraces';

  // Schema adds user-selectable channel + backend data URL
  static get settingSchema() {
    return {
      ...super.settingSchema,
      selectedChannel: { type: SettingTypes.INT, default: 0, label: 'Channel #' },
      dataUrl: {
        type: SettingTypes.STRING,
        default: 'http://127.0.0.1:8000/api/json_path?last=1&json_path=/data_products/NaluWaveformCollection',
        label: 'Data URL',
      },
    };
  }

  // Convert raw JSON into a single Plotly trace
  buildTrace(raw) {
    const wf = raw?.data?.arr?.find(w => w.channel_num === this.settings.selectedChannel);
    if (!wf) return null;
    return { type: 'scatter', mode: 'lines', x: wf.trace.map((_, i) => i), y: wf.trace };
  }

  // First render
  initPlot(json) {
    const t = this.buildTrace(json);
    return { data: t ? [t] : [], layout: { xaxis: { title: 'Sample' }, yaxis: { title: 'ADC' } } };
  }

  // Subsequent updates reuse layout
  updatePlot(json) {
    const t = this.buildTrace(json);
    return { data: t ? [t] : [], layout: undefined };
  }
}
```

**What this shows:**

* How to extend `Plot` with one backend data source.
* Implementing custom settings (channel # setting and overriding default data URL)
* Note: be sure to not touch the layout on `updatePlot`, otherwise things like plot zoom settings will be overwritten on every data update!

---

### 5. Plot Extension (multi backend sources)

```jsx
import Plot from './Plot';
import SettingTypes from '../../enums/SettingTypes';

export default class MultiSourceExample extends Plot {
  static displayName = 'Multi-Source Example';
  static name = 'MultiSourceExample';

  // Schema: multiple URLs, plus update frequency
  static get settingSchema() {
    return {
      dataUrls: {
        type: SettingTypes.ARRAY,
        default: [
          'http://127.0.0.1:8000/api/json_path?last=1&json_path=/data_products/ChannelIntegralHistogramCollection',
          'http://127.0.0.1:8000/api/json_path?last=1&json_path=/data_products/NaluWaveformCollection',
        ],
        label: 'Data URLs (multi-source)',
      },
      updateFrequency: { type: SettingTypes.NUMBER, default: 2, label: 'Update Interval (s)' },
    };
  }

  // Declare this figure uses multiple backend sources
  getDataUrls() { 
    return this.settings.dataUrls || []; 
  }

  // Initial render: build layout once + first data traces
  initPlot(dataMap) {
    const traces = this.buildTraces(dataMap);

    return {
      data: traces,
      layout: {
        grid: { rows: 2, columns: 1, pattern: 'independent' },
        xaxis: { title: 'Integral bins' },
        yaxis: { title: 'Counts' },
        xaxis2: { title: 'Sample index' },
        yaxis2: { title: 'ADC value' },
      },
    };
  }

  // Updates: only update the data, reuse layout
  updatePlot(dataMap) {
    const traces = this.buildTraces(dataMap);
    return { data: traces, layout: undefined };
  }

  // Shared trace builder (used by both init and update)
  buildTraces(dataMap) {
    const [histUrl, waveUrl] = this.settings.dataUrls;
    const hist = this.parseHistogram(dataMap[histUrl]?.data);
    const wave = this.parseWaveform(dataMap[waveUrl]?.data);

    const traces = [];
    if (hist) traces.push({ ...hist, xaxis: 'x1', yaxis: 'y1', line: { color: 'steelblue' } });
    if (wave) traces.push({ ...wave, xaxis: 'x2', yaxis: 'y2', line: { color: 'darkorange' } });
    return traces;
  }

  // Helpers: interpret histogram + waveform JSON into Plotly-friendly format
  parseHistogram(histList) {
    if (!histList?.arr?.length) return null;
    const h = histList.arr[0];
    const nbins = h.fXaxis.fNbins;
    const xmin = h.fXaxis.fXmin;
    const xmax = h.fXaxis.fXmax;
    const binWidth = (xmax - xmin) / nbins;
    return {
      x: Array.from({ length: nbins }, (_, i) => xmin + i * binWidth),
      y: h.fArray.slice(1, nbins + 1),
      name: h.fTitle || h.fName || 'Histogram',
    };
  }

  parseWaveform(waveList) {
    if (!waveList?.arr?.length) return null;
    const wf = waveList.arr[0];
    return { x: wf.trace.map((_, i) => i), y: wf.trace, name: `Waveform ch ${wf.channel_num}` };
  }
}
```

**What this shows:**

* How to extend `Plot` with multiple backend sources.
* `getDataUrls` replaces `getDataUrl` (MUST be manually overridden for multi URL mode). 
* Data combined into **two independent subplots** (histogram + waveform).

---

## Data Update Modes

The **DataFetchManager** controls how often URLs are fetched and how updates are delivered to figures. Two global scheduling strategies are supported:

### Sync Mode (default)

* Each unique URL is fetched **once per interval**, regardless of how many figures subscribe to it.
* The interval is the **fastest requested rate** among subscribers.
* Ensures **coordinated updates** across figures that share the same data.
* Reduces backend load (no duplicate requests).
* Some figures may receive updates more frequently than their requested frequency.

### Async Mode

* Each subscriber maintains its **own independent interval**, even if multiple figures use the same URL.
* Figures update **exactly at their configured frequency**.
* Allows independent refresh phases (figures may appear slightly out of sync).
* Increases backend load if many figures subscribe to the same URL.

Switching between modes is global:

```js
dataFetchManager.setMode('sync');   // coordinated updates (default)
dataFetchManager.setMode('async');  // independent updates
```

There is a checkbox on the sidebar that the user can click to toggle between these two modes. The "best practice" strategy is to have the backend webserver throttle users if they request too much data, which can happen in async mode. However, it is also possible to remove the ability for clients to toggle this mode entirely by editting the frontend webserver code.

---

