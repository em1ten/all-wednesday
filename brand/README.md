# Wednesday Wire brand files

The owl mark is a vector redraw of the generated logo sheet. Every file here comes from the same drawing as the `BRAND_OWL` constant in `build_site.py`.

## Colours
| Name | Hex | Use |
|---|---|---|
| Navy | `#16233B` | Main background, light-mode ink |
| Blue | `#0353A4` | "Wire" and the book bars on light backgrounds (same as the site's link/accent blue) |
| Yellow | `#F5C518` | "Wire" and the book bars on navy or dark backgrounds (same as the site's dark-mode accent) |
| Dark | `#171717` / `#0A0A0A` | Dark-mode backgrounds (match the site's dark theme) |
| White | `#FFFFFF` | Ink on navy or dark backgrounds |

Wordmark: Inter ExtraBold (800), "Wednesday" in ink and "Wire" in the accent colour.

## Files
| File | What it is |
|---|---|
| `owl-light.svg/.png` | Owl for light backgrounds (navy and blue) |
| `owl-dark.svg/.png` | Owl for dark backgrounds (white and yellow) |
| `owl-on-navy.svg/.png` | Owl for navy backgrounds (white and yellow) |
| `owl-mono-black` / `owl-mono-white` | One-colour versions |
| `icon-navy` / `icon-dark` / `icon-yellow` | Square app icons |
| `badge-navy` / `badge-dark` / `badge-yellow` / `badge-white` | Round badges with transparent corners |
| `logo-horizontal-light/dark/on-navy.png` | Owl, divider and wordmark (transparent background) |
| `logo-stacked-light/dark/on-navy.png` | Owl above the stacked wordmark (transparent background) |
| `kofi-avatar.png`, `kofi-cover.png` | Ko-fi profile picture (1000×1000) and cover (1500×500) |

The site files in the repo root (`favicon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `share.png`) use the same artwork. Rule of thumb: blue on light backgrounds, yellow on navy or dark ones. `favicon.svg` uses a navy tile, which switches to the dark-mode grey when the browser is in dark mode.
