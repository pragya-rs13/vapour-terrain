# Vapour Terrain

My portfolio. A single HTML file contains most assets, doesn't require runtime dependencies, package installs, or external asset requests.

## Landing page

| Desktop · Light | Mobile · Dark |
| --- | --- |
| <img src="docs/desktop.jpg" alt="Desktop landing page with a coral sun above a dotted landscape" width="720"> | <img src="docs/mobile.jpg" alt="Mobile landing page with stacked type and a dark background" width="195"> |

## Run locally

Open `index.html` directly, or run these commands from the repository root with Python 3 installed. The temporary directory keeps Git files and documentation out of the web server.

```sh
preview_dir="$(mktemp -d)"
cp index.html "$preview_dir/index.html"
python3 -I -m http.server 8274 --bind 127.0.0.1 --directory "$preview_dir"
```

Visit [the local preview](http://127.0.0.1:8274/index.html). After editing, copy the updated HTML into the preview directory and reload. Press Ctrl+C to stop the server.

## Build and verify

The checked-in `index.html` is ready to serve. To create a deployment directory from a clean checkout, run the following command.

```sh
mkdir -p dist && cp index.html dist/index.html
```

Publish only `dist/`. Confirm that it contains just `index.html` and that the file matches the source with `cmp index.html dist/index.html`.

- Test About, Resume, Work and Projects on a wide screen and in the mobile menu. Escape closes a panel.
- Switch themes. Use Space to pause or resume the landscape and hold either arrow key to change speed. Reduced motion starts paused.
- In Resume, select **Download Resume.PDF**. Check that the dated PDF downloads in one click and matches the visible résumé. Browsers without gzip decompression support offer a print fallback.

## Updating the résumé

The PDF is a gzip-compressed snapshot embedded in the HTML. Text edits alone do not refresh the download. In the maintainer workspace, edit the résumé section in `src/index.html` and run `python3 tools/pack_resume.py` from the parent workspace with ReportLab and pypdf available. The helper is outside this repository and is unnecessary for hosting or previewing a checkout.

Review the regenerated PDF before committing the HTML. Treat all embedded content as public, including contact details and PDF metadata.
