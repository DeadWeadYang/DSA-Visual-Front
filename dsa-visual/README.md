# DSA Visual Dist

Static embed:

```html
<dsa-trace-player
  src="./trace.jsonl"
  assets-base="./dsa-visual/assets/"
  animation-speed="150">
</dsa-trace-player>
<script src="./dsa-visual/dsa-visual.js"></script>
```

JS API:

```js
const player = DSAVisual.mount("#player", {
  traceText,
  assetsBase: "./dsa-visual/assets/",
  animationSpeed: 150
});

player.setAnimationSpeed(90);
```

The built-in toolbar also includes a speed selector. Host pages can keep their
own selector and call `setAnimationSpeed(ms)` on the mounted player.

Interactive input:

```html
<script src="./dsa-visual/input/dsa_algorithm_catalog.js"></script>
<script src="./dsa-visual/input/dsa_input_helper.js"></script>
<script src="./dsa-visual/dsa-visual.js"></script>
```

Static interactive pages can load pre-generated traces without any backend.

Full-chain arbitrary input requires a backend compatible with `POST /api/traces`.
The backend does not have to be Node. If you use the provided Node reference service,
configure compiler path in the trace service config.

Windows example:

```json
{
  "compiler": "<path-to-g++>",
  "cppStandard": "c++20",
  "includeDirs": ["."]
}
```

If the compiler command is already available in the service process `PATH`, a command name is enough:

```json
{
  "compiler": "g++",
  "cppStandard": "c++20",
  "includeDirs": ["."]
}
```

Examples:

- `examples/embed.html`
- `examples/api.html`
- `examples/static-interactive.html`
- `examples/full-chain.html`

Licenses and notices:

- `licenses/JSAV-MIT-license.txt`
- `licenses/THIRD_PARTY_NOTICES.md`
