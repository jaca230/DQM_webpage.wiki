# Figures

Figures are the core visual components of the DQM Webpage Frontend. They can represent plots, tables, or static visualizations. Each figure is configurable and updates dynamically from backend data sources.

---

## Base Classes

All figures extend from one of the provided base classes:

* **`Figure`** – Core class with update loop, settings, and lifecycle hooks.
* **`Plot`** – Extends `Figure`, provides Plotly-based visualization (`react-plotly.js`).
* **`Table`** – Extends `Figure`, renders tabular data.
* **`StaticFigure`** – For figures that do not update dynamically.

These base classes are imported from the `src/figures` directory.

---

## Lifecycle

Each figure follows a lifecycle:

* **`onInit()`** – Called once on creation. Fetches initial data.
* **`onUpdateTick()`** – Called periodically based on the update frequency. Fetches new data and refreshes the visualization.
* **`render()`** – Defines the UI output (e.g., Plotly plot, HTML table, static label).

Update intervals are controlled by the `updateFrequency` setting (in seconds).

---

## Settings System

Figures define configurable options through a **settings schema**.
Each setting uses a type from `SettingTypes`:

* `NUMBER`
* `STRING`
* `BOOLEAN`
* `ARRAY`
* `OBJECT`

Example schema:

```js
static get settingSchema() {
  return {
    text: {
      type: SettingTypes.STRING,
      default: 'Hello world',
      label: 'Label Text',
    },
    fontSize: {
      type: SettingTypes.NUMBER,
      default: 16,
      label: 'Font Size (px)',
    },
  };
}
```

The **Settings Menu** UI reads this schema to generate editable fields automatically.

---

## Example: Label Figure

A minimal static text figure:

```jsx
import React from 'react';
import StaticFigure from './StaticFigure';
import SettingTypes from '../enums/SettingTypes';

export default class Label extends StaticFigure {
  static displayName = 'Label';
  static name = 'Label';

  static get settingSchema() {
    return {
      text: {
        type: SettingTypes.STRING,
        default: 'Click to edit label...',
        label: 'Label Text',
      },
      fontSize: {
        type: SettingTypes.NUMBER,
        default: 16,
        label: 'Font Size (px)',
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

Extending the `Table` base class:

```jsx
import React from 'react';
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

Extending the `Plot` base class:

```jsx
import Plot from './Plot';

export default class SinePlot extends Plot {
  static displayName = 'Sine Plot';
  static name = 'SinePlot';

  initPlot() {
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(val => Math.sin(val));

    return {
      data: [
        { x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }
      ],
      layout: {
        title: 'Sine Wave',
        xaxis: { title: 'X' },
        yaxis: { title: 'sin(X)' },
      },
    };
  }

  updatePlot() {
    // Generate new data only — do not modify layout so zoom/pan is preserved
    const x = Array.from({ length: 100 }, (_, i) => i / 10);
    const y = x.map(val => Math.sin(val + Date.now() / 1000)); // shifting phase over time

    return {
      data: [
        { x, y, type: 'scatter', mode: 'lines', marker: { color: 'blue' } }
      ],
      layout: undefined, // leave layout unchanged
    };
  }
}
```

---

## Local Registration

* Figures placed in `src/figures` are automatically registered on app startup by the `FigureRegistry`.
* Each figure must export a default class with a unique `name` and `displayName`.

---
