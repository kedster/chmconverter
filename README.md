# CHM to JSON Converter

Extract API class names and descriptions from Windows Compiled HTML Help files. The converter runs in the browser and exports JSON or CSV. The input file stays on your machine.

## Try it

From a copy of this repository, serve the folder with Python.

```sh
python -m http.server 8000
```

1. Open [localhost:8000](http://localhost:8000/).
2. Drop [device-monitor.chm](examples/device-monitor.chm) onto the page.
3. Choose **Download JSON**. The output should match [device-monitor.expected.json](examples/device-monitor.expected.json).

The [sample topic](examples/device-monitor.html) is original test content stored uncompressed in the CHM. It contains one class, `DeviceMonitor`.

## What the extractor supports

The browser checks the CHM header, looks for readable text, and matches class headings and descriptions. Results depend on how the help file stores its text. The extractor has no LZX decompressor, so it can miss topics stored only in compressed sections.

## Tests

```sh
npm ci
npm test
```

The suite covers header validation, class matching, and UI behavior. See [the testing notes](docs/TESTING.md) for details.
