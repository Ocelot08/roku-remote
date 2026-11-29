# Roku Remote

A small installable web app (PWA) for controlling a Roku from a phone. At
home it sends commands straight to the Roku over Wi-Fi (ECP, port 8060);
away from home it can fall back to Home Assistant. `README.md` is the
user-facing guide; read it first.

## Files

- `index.html`, `app.js`: the whole app (no framework, no build step).
- `api.php`: a tiny settings store, so every phone in the house shares the
  same devices and app shortcuts. It writes to a `roku-remote-data` folder
  next to the site folder on the server.
- `sw.js`, `manifest.json`, `icons/`: the PWA shell. Bump the cache name in
  `sw.js` whenever app files change, or phones keep the old version.

## Running it

There is nothing to build.

```
php -S 0.0.0.0:8787
```

Then open `http://<computer's LAN IP>:8787` on a phone. On Windows, use PHP
for Windows or run the same command under WSL. It must be served over
plain HTTP on the local network: an HTTPS page cannot call the Roku's HTTP
address. `python3 -m http.server` loads the page but cannot run
`api.php`, so settings will not be shared.

The live copy is served by PHP on a home server (see `README.md`,
Hosting). To update it, copy the repo's files over the old ones; leave
`roku-remote-data` alone.

## Rules

- This repository is public. Never commit device IPs, Home Assistant URLs
  or tokens, or anything from `roku-remote-data`; they are entered in the
  app's Settings and stored on the server only. `.gitignore` already
  excludes `roku-remote-data/`.
- Keep it dependency-free and buildless.

## State

Working and in daily use. No open decisions are recorded.

## Not in git

- `roku-remote-data/` on the server: the shared devices, shortcuts and the
  Home Assistant token. It stays on the server.
- An older private copy of this project, whose history has personal
  settings in it, stays private and is not to be pushed anywhere.
