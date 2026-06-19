# Third-Party Notices

This distribution includes DSA Visual runtime files and bundled third-party
browser libraries required by JSAV-based rendering.

## JSAV

- Package: JSAV - The JavaScript Algorithm Visualization Library
- Upstream: https://github.com/vkaravir/JSAV
- Homepage: http://jsav.io/
- License: MIT
- License file in this dist: `licenses/JSAV-MIT-license.txt`

Files copied from or built from JSAV include:

- `assets/build/JSAV.js`
- `assets/css/JSAV.css`
- `assets/css/images/*`

## Bundled Browser Libraries

The following libraries are bundled under `assets/lib/` because JSAV uses
them at runtime:

| File | Library | Notice visible in bundled file |
| --- | --- | --- |
| `assets/lib/jquery.min.js` | jQuery 2.2.4 | jQuery Foundation, jquery.org/license |
| `assets/lib/jquery-ui.min.js` | jQuery UI 1.11.4 | Copyright jQuery Foundation and contributors, MIT |
| `assets/lib/jquery.transit.js` | jQuery Transit 0.9.9 | Copyright Rico Sta. Cruz, MIT |
| `assets/lib/raphael.js` | Raphaël 2.1.2 | Copyright Dmitry Baranovskiy and Sencha Labs, MIT |
| `assets/lib/dagre.min.js` | Dagre bundle | Contains Dagre 0.4.5, Graphlib 0.7.4 and cp-data 1.1.3 version markers |

The local `dagre.min.js` file does not contain a full license header. Before
public redistribution outside this project, verify and include the exact
upstream license texts for Dagre and the libraries bundled inside it.

## DSA Visual Extensions

The following files are DSA Visual project extensions around JSAV:

- `dsa-visual.js`
- `dsa-visual.css`
- `assets/css/dsa_visual_component.css`
- `assets/ext/bug_fix.js`
- `assets/ext/binary_tree_rotation.js`
- `assets/ext/ds_trace_player.js`
- `assets/ext/dsa_code_trace.js`
- `input/dsa_algorithm_catalog.js`
- `input/dsa_input_helper.js`

Their license should follow the DSA Visual project license once the project
root license is finalized.
