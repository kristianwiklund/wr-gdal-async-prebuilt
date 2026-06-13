# wr-gdal-async-prebuilt

Prebuilt [gdal-async](https://www.npmjs.com/package/gdal-async) native binaries for use by [signalk-weather-routing](https://github.com/kristianwiklund/signalk-weather-routing).

Each release is tagged `gdal-async-{version}` and contains four binary tarballs:

| Asset | Platform | Node ABI |
|---|---|---|
| `gdal-binary-x64-node22.tar.gz` | linux/x64 | v127 (Node 22) |
| `gdal-binary-x64-node24.tar.gz` | linux/x64 | v137 (Node 24) |
| `gdal-binary-arm64-node22.tar.gz` | linux/arm64 | v127 (Node 22) |
| `gdal-binary-arm64-node24.tar.gz` | linux/arm64 | v137 (Node 24) |

## Triggering a new build

Use the **Build gdal-async binaries** workflow dispatch, providing the exact gdal-async npm version to build (e.g. `3.12.3`). The workflow builds from source on native x64 and arm64 runners and publishes a GitHub Release with the four tarballs.

Run a new build whenever:
- gdal-async publishes a new version that signalk-weather-routing needs to depend on, or
- A new Node.js LTS introduces a new ABI version that must be supported.
