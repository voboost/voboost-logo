# Voboost Logo

Official logo assets for the voboost project.

## Logo Variants

| Image                                               | File                         | Description                       |
| --------------------------------------------------- | ---------------------------- | --------------------------------- |
| ![Default logo](voboost-logo.svg)                   | voboost-logo.svg             | Default variant for any use       |
| ![Team logo](voboost-logo-team.svg)                 | voboost-logo-team.svg        | Team chat version                 |
| ![Plain logo](voboost-logo-plain.svg)               | voboost-logo-plain.svg       | Plain logo ready for variants     |
| ![Opaque raster logo](voboost-logo-white-black.png) | voboost-logo-white-black.png | 400x400 PNG on a light background |

Source files (with `_source` suffix) contain the original editable versions.
The `_grid` version contains grid/construction variant.

## Optimize SVG files

Install dependencies and optimize the production SVG files:

```sh
npm ci
npm run optimize
```

The command uses `config/config-svgo.js`. Editable source variants
(`_source.svg`) and construction grids (`_grid.svg`) are excluded.

## License

All logo assets in this repository, including SVG, PNG, editable source, and grid variants, are available under the [MIT License](LICENSE). Commercial use, modification, and redistribution are permitted under its terms.

A [Russian translation](LICENSE.ru.md) is provided for convenience; the English license text applies.
