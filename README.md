# Cipher — SSL Certificate Checker

A mini full-stack project that checks a domain's SSL/TLS certificate: validity, expiry, issuer, key strength, and a simple security score — built with a plain HTML/CSS/JS frontend and a Node.js/Express backend that talks TLS directly.

## Tech stack

| Layer      | Choice                                   |
|------------|-------------------------------------------|
| Frontend   | HTML, CSS, JavaScript (no framework)       |
| Backend    | Node.js + Express                          |
| Cert logic | Node's built-in `tls` and `crypto` modules |
| Frontend host | Netlify or GitHub Pages                 |
| Backend host  | Render                                  |

## How it works

The backend opens a raw TLS socket to `<domain>:443` (using `tls.connect`), reads the peer certificate off the handshake, and reports on it — it never fetches the site's actual page content. `crypto` is used to independently derive a SHA-256 fingerprint of the certificate as a cross-check.

## Project structure

```
ssl-checker/
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   ├── assets/logo.png
│   └── favicon.ico
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── routes/ssl.js
│   └── controllers/sslController.js
└── README.md
```

## Features

- Enter any domain and check its live SSL certificate
- Full certificate detail: issuer, subject, validity window, serial number, fingerprint, SAN, key strength
- 0–100 security score with a label (Excellent / Good / Fair / Poor)
- Valid / expired / invalid status with days remaining
- Copy details to clipboard, or download a JSON report
- Recent search history (stored locally in the browser)
- Dark / light mode toggle
- Responsive, glassmorphism UI

## Running locally

### 1. Backend

```bash
cd backend
npm install
npm run dev        # or: npm start
```

The API starts on `http://localhost:5000` by default. Health check: `GET /`.

**Endpoint**

```
POST /api/ssl/check
Content-Type: application/json

{ "domain": "google.com" }
```

Returns a JSON certificate report, or a `400`/`502` with an `error` message if the domain is invalid or unreachable.

### 2. Frontend

Just open `frontend/index.html` in a browser, or serve the folder with any static server:

```bash
cd frontend
npx serve .
```

`script.js` automatically points at `http://localhost:5000` when running on `localhost`. Before deploying, update the production fallback URL in `script.js`:

```js
const API_BASE_URL = ... : "https://YOUR-RENDER-BACKEND-URL.onrender.com";
```

## Deployment

**Backend (Render)**
1. Push this repo to GitHub.
2. In Render, create a new **Web Service**, root directory `backend/`.
3. Build command: `npm install` — Start command: `npm start`.
4. Note the deployed URL and paste it into `frontend/script.js`.

**Frontend (Netlify or GitHub Pages)**
- **Netlify**: new site from Git, base directory `frontend/`, no build command needed (static site).
- **GitHub Pages**: enable Pages on the repo, set the source to the `frontend/` folder (or a `gh-pages` branch containing its contents).

## Notes & limitations

- The security score is a simplified heuristic for a mini project (expiry window, key size, self-signed check, TLS version) — it is not a substitute for a full audit like SSL Labs.
- Only port 443 is checked; the tool assumes standard HTTPS.
- CORS is open (`cors()` with defaults) since frontend and backend are deployed separately; tighten this to your frontend's origin before any production use beyond a mini project.
