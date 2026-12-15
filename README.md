# DIS live console for GitHub Pages

A static copy of the x3dgo DIS live console. It needs no server of its own:

- **Simulator mode** (the default): the page runs a synthetic DIS 7 exercise, the gateway's delivery rules and a thin-link model, all in the browser.
- **Live mode**: type the address of an `x3dgo disgw` gateway in the *Live gateway* bar and press *Connect*. The page opens the gateway's WebSocket and shows the real exercise. *Back to simulator* returns to the synthetic one.

This is a prototype. It has not been accredited, certified, or tested against any programme's requirements. It holds no security accreditation and has not been through VV&A or a formal interoperability event.

## What is in the folder

| file | what |
|---|---|
| `index.html` | the console: one file, no build step |
| `vendor/three.min.js` | three.js r128 (MIT, `vendor/three.LICENSE`), so the 3D view works without a CDN. If it is missing the page loads it from cdnjs, and if that fails too the console falls back to the plan view |
| `.nojekyll` | tells GitHub Pages to serve the files as they are |
| `push-dis-console-pages.sh` | creates the repository, pushes this folder and turns on Pages (see below) |

The page loads IBM Plex from Google Fonts; without it the system font is used. Nothing else is fetched except the gateway you name.

## Publish on GitHub Pages

**With the script** (from WSL or any shell with `git` and an authenticated `gh`):

```bash
bash push-dis-console-pages.sh                 # hagopjay/x3d-dis-console, public
REPO=my-console OWNER=someone bash push-dis-console-pages.sh
```

It creates the repository if needed, pushes the folder to `main`, turns on Pages from `main` / root, and prints the address, normally `https://hagopjay.github.io/x3d-dis-console/`. It is safe to rerun: a rerun pushes any changed files as a new commit.

**By hand:**

1. Create a repository (Pages on a free account needs it to be public).
2. Copy the contents of this folder, `.nojekyll` and `vendor/` included, to the repository root, commit and push to `main`.
3. In the repository, open **Settings → Pages**. Under *Build and deployment*, set *Source* to **Deploy from a branch**, pick **main** and **/ (root)**, and save.
4. After a minute the site is at `https://<owner>.github.io/<repository>/`.

To put it inside an existing repository instead, copy the folder to `docs/` (or `docs/dis-console/`) and choose **/docs** in step 3.

## Live mode: run the gateway

Download `x3dgo` for your platform (it is in the project files under `x3d-v3/bin/`, and in the x3d.go releases). It is one static binary.

```bash
# join the DIS channel and serve the WebSocket on port 8080
x3dgo disgw -listen 239.1.2.3:3000 -http 0.0.0.0:8080 \
  -exercise 1 -source-rate 5000 -max-entities 20000 \
  -origin hagopjay.github.io

# no exercise to hand? make a synthetic one
x3dgo dissim -to 239.1.2.3:3000 -n 200 -hz 5
```

`-origin` matters. The gateway accepts WebSocket connections only from pages on localhost, on its own address, or on a host you list with `-origin` (repeatable; `*` wildcards allowed, for example `-origin '*.github.io'`). Without it, a Pages copy of the console is refused with HTTP 403 and the page says so. `/stats` and `/sources`, which fill the *Gateway defences* table, are open to any origin.

`-http 0.0.0.0:8080` listens on every interface; keep the default `127.0.0.1:8080` when the gateway and a TLS proxy run on the same machine.

### What to type in the bar

Any of these works; the page adds `/ws` and works out the `/stats` address:

```
wss://gateway.example.org/ws
wss://gateway.example.org          (same thing)
https://gateway.example.org        (same thing)
gateway.example.org                (wss:// on an https page, ws:// on an http page)
ws://localhost:8080
```

The address is kept in the page's link (`?gw=...`), so a link such as `https://hagopjay.github.io/x3d-dis-console/?gw=wss://gateway.example.org/ws` opens straight into live mode. The last address used is also remembered in the browser.

## https pages and ws:// (mixed content)

GitHub Pages serves only over https. A browser will not open an unencrypted `ws://` connection from an https page to another machine, so `ws://10.0.0.5:8080` is refused before anything is sent. The page catches this, explains it and stays in simulator mode. The gateway itself speaks plain HTTP and WebSocket, so give it TLS in one of these ways:

1. **Reverse proxy with a certificate** (best for a fixed server). Caddy gets and renews a Let's Encrypt certificate by itself when the name resolves to the machine and ports 80 and 443 are open:

   ```
   # Caddyfile
   gateway.example.org {
       reverse_proxy 127.0.0.1:8080
   }
   ```

   nginx works too; it needs the WebSocket upgrade headers:

   ```nginx
   location / {
       proxy_pass http://127.0.0.1:8080;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       proxy_set_header Host $host;
       proxy_read_timeout 1h;
   }
   ```

   Then connect to `wss://gateway.example.org/ws`.

2. **A tunnel** (no open ports, no certificate to manage). For example `cloudflared tunnel --url http://127.0.0.1:8080` prints a `https://<random>.trycloudflare.com` address; Tailscale Funnel (`tailscale funnel 8080`) gives a `https://<machine>.<tailnet>.ts.net` one. Connect to that address with `wss://`. A tunnel puts the gateway on the internet: anyone with the address can watch the exercise.

3. **An internal certificate** on a closed network: give the proxy a certificate from your own CA (Caddy's `tls internal`, or your organisation's CA) and make sure the browsers trust that CA. If the browser does not trust the certificate, the connection fails without a clear message; open `https://<gateway>/healthz` in a tab once to see the certificate error.

4. **Stay on http**: the gateway serves this same console at `http://<gateway>:8080/console`, and a copy of this folder served from any plain http server can connect to `ws://` addresses.

**Gateway on the same computer.** Chrome, Edge and Firefox treat `ws://localhost` and `ws://127.0.0.1` as safe, so the Pages copy can connect to `ws://localhost:8080` with no TLS. Recent Chrome and Edge ask once whether the site may reach devices on your local network; allow it. Safari refuses; use one of the options above there.

## Security notes

- Live mode only reads. The gateway refuses PDUs from browsers unless it was started with `-allow-write`; leave that off for a public page.
- The gateway has no sign-in. Anyone who can reach its address, and whose page is from an allowed origin, can watch the exercise. Keep it on a network you control, or put authentication in the proxy (for example Caddy's `basic_auth`, or Cloudflare Access in front of a tunnel).
- `-origin` limits which web pages may connect; it does not stop other programs, which can send any Origin header.
- The exercise in simulator mode is synthetic. Entity names, positions and enumerations are invented.

## Tested

Served statically and opened in headless Chrome, with fonts and CDNs blocked, against x3dgo `disgw` fed by `dissim` (60 entities):

| case | result |
|---|---|
| simulator, http | 148 entities, 3D view from the vendored three.js |
| `?gw=localhost:8080` from an http page | live, 60 entities |
| https page → `wss://` through a Caddy TLS proxy | live, 60 entities, sources table filled |
| typing `gw.test:9443` in the bar on an https page | defaults to `wss://`, live |
| https page → `ws://` to another host | refused before connecting; explanation shown; simulator keeps running |
| https page → `ws://localhost:8080` | live |
| page origin not in `-origin` | gateway answers 403; page says to add `-origin`, retries with back-off |
| *Back to simulator* | simulator restarts |
| `ftp://x` | rejected with a message |
