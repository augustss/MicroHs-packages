# MicroHs Prebuilt Packages

Prebuilt `.pkg` files for all packages in [MicroHs `Makefile.packages`](https://github.com/augustss/MicroHs/blob/master/Makefile.packages), published automatically on each MicroHs release tag.

## Accessing packages (CORS-enabled)

Both `raw.githubusercontent.com` and GitHub Pages send `Access-Control-Allow-Origin: *`, so files can be fetched from native `mhs`, `curl`, and browser-based `web-mhs`:

- `https://augustss.github.io/MicroHs-packages/<VERSION>/index.json`
- `https://augustss.github.io/MicroHs-packages/<VERSION>/index.txt`
- `https://augustss.github.io/MicroHs-packages/<VERSION>/<pkg>.pkg`
- `https://raw.githubusercontent.com/augustss/MicroHs-packages/main/<VERSION>/<pkg>.pkg`

Top-level files:
- `versions.txt` — available MicroHs compiler versions
- `latest.txt` — latest published MicroHs version
