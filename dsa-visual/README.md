# DSA Visual Dist

Static embed:

```html
<dsa-trace-player src="./trace.jsonl" assets-base="./dsa-visual/assets/"></dsa-trace-player>
<script src="./dsa-visual/dsa-visual.js"></script>
```

Interactive input:

```html
<script src="./dsa-visual/input/dsa_algorithm_catalog.js"></script>
<script src="./dsa-visual/input/dsa_input_helper.js"></script>
<script src="./dsa-visual/dsa-visual.js"></script>
```

Static interactive pages can load pre-generated traces without any backend.

Full-chain arbitrary input requires a backend compatible with `POST /api/traces`.
The backend does not have to be Node. If you use the provided Node reference service,
configure compiler path in the trace service config, for example:

```json
{
  "compiler": "C:/mingw64/bin/g++.exe",
  "cppStandard": "c++20",
  "includeDirs": ["."]
}
```

Examples:

- `examples/embed.html`
- `examples/api.html`
- `examples/static-interactive.html`
- `examples/full-chain.html`
