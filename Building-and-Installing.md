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


## Deploying

Once the frontend is built (`npm run build`), the static files in `build/` can be served by any web server.

### Option A: Any Static File Server

You can use lightweight servers such as:

```bash
npx serve -s build
```

This serves the frontend at [http://localhost:3000/](http://localhost:3000), but your backend will still run separately on its own port (e.g. `8001`).

---

### Option B: Nginx with API Proxy

For production deployments where you want a **single port** for both frontend and backend, Nginx is recommended.

#### 1. Install Nginx

On most Linux distributions:

```bash
sudo apt install nginx   # Debian/Ubuntu
# or
sudo yum install nginx   # RHEL/CentOS
```

⚠️ You will likely need **sudo privileges** because Nginx writes system-level files (e.g. PID files, `/var/log/nginx/`, `/etc/nginx/`).

If you don’t have root access, you can still run Nginx in **non-root mode** using a local prefix (as in `scripts/nginx/run.sh`), but global installs typically require root.

---

#### 2. Edit `nginx.conf`

In this project, an example config is provided at `scripts/nginx/nginx.conf`:

```nginx
worker_processes  1;

events { worker_connections  1024; }

http {
    error_log scripts/nginx/error.log;
    access_log scripts/nginx/access.log;

    server {
        listen 3000;

        # React build (relative to repo root because of -p)
        root build;
        index index.html;

        location / {
            try_files $uri /index.html;
        }

        # Proxy API requests to FastAPI backend
        location /api/ {
            proxy_pass http://127.0.0.1:8001/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

You may need to edit:

* `listen` → change port if `3000` is in use.
* `proxy_pass` → point to your backend server’s actual host/port.
* `root` → path to your frontend `build/` directory.

---

#### 3. Start/Stop Nginx

Scripts are provided:

```bash
./scripts/nginx/run.sh    # start Nginx with project config
./scripts/nginx/stop.sh   # stop Nginx
```

These scripts run Nginx with a **local prefix**, avoiding system directories, and write PID/logs inside `scripts/nginx/`.

If you’re using a system-wide install (default `/etc/nginx/nginx.conf`), you’ll need `sudo systemctl restart nginx` to apply changes.

---

#### 4. Access the Deployment

Once running, both frontend and backend are accessible from the same port:
[http://localhost:3000/](http://localhost:3000)

---

#### Notes for deployment

* All figure defaults (`dataUrl`) should match the proxied API path (e.g. `/api/...`), otherwise the user will have to manually change them for every added figure.
* If plugins are still pointing to `127.0.0.1:8001` directly, update their defaults.


