# dashboard-assets

Small visual pieces for BI dashboards (Preset / Superset Markdown tiles): thin dividers that match the Preset look (teal charts, green accents), plus a zinc + blue set, so every dashboard looks like part of the same set.

## Dividers

| File | Look |
|---|---|
| `dividers/divider-23646e.png` | solid slate teal `#23646E` (**main divider**) |
| `dividers/divider-136885.png` | solid deep teal blue `#136885` |
| `dividers/divider-1d7182.png` | solid teal blue `#1D7182` |
| `dividers/divider-177477.png` | solid dark teal `#177477` |
| `dividers/divider-087478.png` | solid dark teal `#087478` |
| `dividers/divider-teal-dark-fade.png` | `#087478` → `#177477` → light teal |
| `dividers/divider-teal-green.png` | chart teal → Preset green → light teal |
| `dividers/divider-teal-fade.png` | chart teal fading to white |
| `dividers/divider-teal.png` | solid chart teal |
| `dividers/divider-blue-zinc.png` | blue → light blue → zinc |
| `dividers/divider-blue-fade.png` | blue fading to white |
| `dividers/divider-blue.png` | solid blue |
| `dividers/divider-zinc.png` | solid light zinc |

![divider](dividers/divider-23646e.png)

### Use it in a Markdown tile

```html
<img src="https://raw.githubusercontent.com/Ahadmoen/dashboard-assets/main/dividers/divider-23646e.png" width="100%" height="3">
```

- `width="100%"`: full width of the tile. Make the tile span the whole row.
- `height="3"`: thickness in pixels (2 = thinner, 4 = bolder).
- Drag the tile to its smallest height so no scrollbar shows.

Superset sanitises Markdown like GitHub does, so `style` attributes are removed and images must come from an `https` link. `width` and `height` on `<img>` are kept.

## Palette

| Name | Hex | Use |
|---|---|---|
| Slate teal | `#23646E` | dividers (main) |
| Deep teal blue | `#136885` | dividers |
| Teal blue | `#1D7182` | dividers |
| Dark teal | `#177477` | dividers |
| Dark teal 2 | `#087478` | dividers, accents |
| Chart teal | `#007A87` | Preset's default first series (Big Number trendlines) |
| Preset green | `#1D997A` | buttons, active tab |
| Light teal | `#CFE6E8` | area fill end, soft lines |
| Blue 600 | `#2563EB` | main series, accents |
| Blue 400 | `#60A5FA` | second series |
| Zinc 900 | `#18181B` | text |
| Zinc 500 | `#71717A` | muted text, axes |
| Zinc 300 | `#D4D4D8` | gridlines, dividers |
