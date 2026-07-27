# Automated-asar — Server

This directory contains a simple Node.js + Express server used by the Automated-asar front-end.

Short deployment summary (the quick version you asked for):

- Put the `server/` folder in your GitHub repo (this repo already contains it).
- Deploy on Render (recommended) or Railway — their free tiers work.
- IMPORTANT: Add a persistent disk and mount it at `/data` so uploaded files survive restarts.
- After deployment you'll get a URL like `https://automated-server-xxxx.onrender.com`.

Point the front-end at the server
- Open `index.html` in the front-end build and find near the top of the script:

  window.AUTOMATED_API_URL = '';

- Set it to your server URL, for example:

  window.AUTOMATED_API_URL = 'https://automated-server-xxxx.onrender.com';

- Re-deploy the front-end the same way you did before (unzip → Netlify Drop → PWABuilder → APK). Every device (teacher + students) needs this built-in URL so they all talk to the same server.

Running locally
- Install dependencies:

  cd server
  npm install

- Start the server:

  npm start

- By default the server listens on port 3000. You can change the port with `PORT` environment variable.

Docker
- A Dockerfile is included. The server expects a persistent volume mounted at `/data`.

Render / Railway notes
- On Render: create a new Web Service from this repo. Set the build command `npm install` and start command `npm start`.
  - Add a persistent disk (e.g., 1 GB) and set the disk mount path to `/data`.
  - Optionally set `DATA_DIR` env to `/data` and `PORT` if needed.

- On Railway: add service, set `DATA_DIR=/data`, and attach a persistent plugin or volume and mount to `/data`.

Endpoints
- GET /               -> { ok: true }
- POST /upload        -> accepts multipart form field `file`, stores to disk and returns JSON { filename, path }
- GET /files          -> lists filenames
- GET /files/:name    -> downloads the file

Security & production notes
- This is a minimal example. For production consider:
  - Authentication / access control
  - Virus scanning / file size limits
  - HTTPS (Render / Railway provide it automatically)
  - Backups for your persistent disk

