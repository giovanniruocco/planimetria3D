---
name: verify-site
description: Validates planimetria3D static assets, embedded JSON models, inline JS syntax, and headless WebGL rendering across all modes and versions.
---
# Verify Site (`planimetria3D`)

This repository is a zero-build static web application deployed directly from `main` via GitHub Pages.

## Architecture Notes

- `index.html` is the entry shell exposing `window.__site`. Its `VERSIONS` list maps each version (`v1.4` base with empty suffix, plus `v1.2`, `v1.4.2`, `v1.4.3`, `v1.5`) to `planimetria-3d<suffix>.html` and `prima-persona<suffix>.html`.
- `planimetria-3d*.html` (`window.__spaccato`) and `prima-persona*.html` (`window.__walk`) are standalone HTML pages importing Three.js `0.160.0` from jsDelivr CDN (`https://cdn.jsdelivr.net/npm/three@0.160.0/+esm`) with embedded `<script type="application/json">` scene models.
- `tour-360.html` (`window.__tour360`) is a zero-CDN WebGL2 360° viewer pinned to `v1.4` that lazy-loads station scripts from `panoramas/<id>.js`.
- Local preview server: `python3 -m http.server 8000` (configured as an auto-started background terminal in `.agents/environment.json`).

## 1. Static Integrity & Syntax Check

Run from the repository root to verify all version targets, panorama scripts, embedded JSON payloads, and JavaScript syntax:

```bash
python3 - <<'PY'
import glob, json, os, re, subprocess, tempfile

with open("index.html", encoding="utf-8") as f:
    versions = json.loads(re.search(r"var VERSIONS\s*=\s*(\[[^\n;]+\]);", f.read()).group(1))
for v in versions:
    for mode in ("planimetria-3d", "prima-persona"):
        fname = f"{mode}{v['suffix']}.html"
        assert os.path.isfile(fname), f"Missing {fname}"
assert os.path.isfile("tour-360.html"), "Missing tour-360.html"

with open("tour-360.html", encoding="utf-8") as f:
    tour_data = json.loads(re.search(r'<script id="tour-data" type="application/json">([\s\S]*?)</script>', f.read()).group(1))
for station in tour_data["stations"]:
    assert os.path.isfile(f"panoramas/{station['id']}.js"), f"Missing panoramas/{station['id']}.js"

for jf in sorted(glob.glob("panoramas/*.js")):
    subprocess.run(["node", "--check", jf], check=True)

with tempfile.TemporaryDirectory() as td:
    for hf in sorted(glob.glob("*.html")):
        with open(hf, encoding="utf-8") as f:
            content = f.read()
        for i, m in enumerate(re.finditer(r"<script([^>]*)>([\s\S]*?)</script>", content)):
            attrs, body = m.group(1), m.group(2)
            if not body.strip():
                continue
            if "application/json" in attrs:
                json.loads(body)
                continue
            ext = ".mjs" if 'type="module"' in attrs or "type='module'" in attrs else ".cjs"
            tmp = os.path.join(td, f"{hf}.{i}{ext}")
            with open(tmp, "w", encoding="utf-8") as out:
                out.write(body)
            subprocess.run(["node", "--check", tmp], check=True)
print("Static validation passed.")
PY
```

## 2. Headless Chrome WebGL E2E Check

Run from the repository root to serve the site locally and verify `index.html`, `planimetria-3d`, `prima-persona`, and `tour-360` render without console or page errors:

```bash
python3 -u - <<'PY'
import http.server, shutil, threading
from playwright.sync_api import sync_playwright

class QuietHandler(http.server.SimpleHTTPRequestHandler):
    def log_message(self, format, *args):
        pass

server = http.server.ThreadingHTTPServer(("127.0.0.1", 0), QuietHandler)
port = server.server_address[1]
threading.Thread(target=server.serve_forever, daemon=True).start()
base = f"http://127.0.0.1:{port}"

try:
    with sync_playwright() as p:
        launch_kwargs = {
            "headless": True,
            "args": [
                "--no-sandbox",
                "--disable-dev-shm-usage",
                "--use-gl=angle",
                "--use-angle=swiftshader",
                "--enable-webgl",
                "--ignore-gpu-blocklist",
            ],
        }
        chrome = shutil.which("google-chrome") or shutil.which("chromium") or shutil.which("chromium-browser")
        if chrome:
            launch_kwargs["executable_path"] = chrome
        browser = p.chromium.launch(**launch_kwargs)
        page = browser.new_page(viewport={"width": 1280, "height": 800})
        errors = []
        page.on("pageerror", lambda err: errors.append(f"pageerror: {err}"))
        page.on("console", lambda msg: errors.append(f"console.{msg.type}: {msg.text}") if msg.type == "error" else None)

        page.goto(f"{base}/index.html", wait_until="domcontentloaded")
        page.click('button.mode[data-mode="planimetria-3d"]')
        page.wait_for_function("window.__site.ready['planimetria-3d'] === true", timeout=20000)
        page.click('#modeNav button[data-to="prima-persona"]')
        page.wait_for_function("window.__site.ready['prima-persona'] === true", timeout=20000)
        page.click('#modeNav button[data-to="tour-360"]')
        page.wait_for_function("window.__site.ready['tour-360'] === true", timeout=20000)
        page.click('#bar .ver button[data-v="v1.5"]')
        page.wait_for_function("window.__site.version() === 'v1.5' && window.__site.ready['prima-persona'] === true", timeout=20000)
        page.click('#modeNav button[data-to="planimetria-3d"]')
        page.wait_for_function("window.__site.ready['planimetria-3d'] === true", timeout=20000)

        browser.close()
        assert not errors, f"Runtime errors: {errors}"
        print("Headless WebGL E2E check passed.")
finally:
    server.shutdown()
PY
```
