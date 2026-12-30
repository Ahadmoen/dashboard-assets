# dashboard-assets

Small visual pieces for BI dashboards (Preset / Superset Markdown tiles): thin dividers in one zinc + blue palette, so every dashboard looks like part of the same set.

## Dividers

| File | Look |
|---|---|
| `dividers/divider-blue-zinc.png` | blue → light blue → zinc (main divider) |
| `dividers/divider-blue-fade.png` | blue fading to white |
| `dividers/divider-blue.png` | solid blue |
| `dividers/divider-zinc.png` | solid light zinc |

![divider](dividers/divider-blue-zinc.png)

### Use it in a Markdown tile

```html
<img src="https://raw.githubusercontent.com/Ahadmoen/dashboard-assets/main/dividers/divider-blue-zinc.png" width="100%" height="3">
```

- `width="100%"`: full width of the tile. Make the tile span the whole row.
- `height="3"`: thickness in pixels (2 = thinner, 4 = bolder).
- Drag the tile to its smallest height so no scrollbar shows.

Superset sanitises Markdown like GitHub does, so `style` attributes are removed and images must come from an `https` link. `width` and `height` on `<img>` are kept.

## Palette

| Name | Hex | Use |
|---|---|---|
| Blue 600 | `#2563EB` | main series, accents |
| Blue 400 | `#60A5FA` | second series |
| Zinc 900 | `#18181B` | text |
| Zinc 500 | `#71717A` | muted text, axes |
| Zinc 300 | `#D4D4D8` | gridlines, dividers |
