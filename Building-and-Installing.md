# Getting Started

This page explains how to install and run the **DQM Webpage Frontend** locally.

---

## Prerequisites

Make sure you have the following installed:

* **Node.js** ≥ 16.0.0
* **npm** ≥ 8.0.0

You can check versions with:

```bash
node -v
npm -v
```

If missing, download from [nodejs.org](https://nodejs.org/).

---

## Installation

Clone the repository and navigate into the frontend directory:

```bash
git clone https://github.com/jaca230/DQM_webpage.git
cd DQM_webpage
```

Install dependencies:

```bash
npm install
```

---

## Running the Development Server

Start the local dev server:

```bash
npm start
```

By default, the React app runs at:

[http://localhost:3000/](http://localhost:3000)

---

## Build for Production

To build a production-ready bundle:

```bash
npm run build
```

This generates a `build/` directory containing static assets that can be deployed with any web server.

---


