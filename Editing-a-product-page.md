# Editing a product page

Each product owns two folders and nothing else.

| What | Where |
|---|---|
| Content: name, pitch, features, steps, downloads, docs links | `site/app/products/<slug>/product.json` |
| Public files: screenshots and product images | `site/assets/products/<slug>/` |
| Optional: your own page layout | `site/app/products/<slug>/template.php` |

Without a `template.php`, the page uses the shared product template, driven entirely by `product.json`. Start there.

## Common fields in product.json

- `name`, `short`, `tagline`, `pitch`: the title and the opening copy.
- `mark`: which brand mark shows next to the name (`chameleon`, `showrunner`, `gaming`).
- `features`: a list of `{title, text}`.
- `steps`, `needs`, `firstLaunch`: the install section.
- `downloads` and `appVersion` (desktop apps): one entry per system with `os`, `label`, `url` and an optional `note`.
- `hero` and `gallery`: screenshots, referenced as `/assets/products/<slug>/<file>`.
- `docs`: links into the product's own wiki.

Use an existing product's `product.json` as the model.

## Screenshots

WebP or PNG, 1280 px wide, no personal data, no old product names.

## Going live

Merging a change does not publish it. The site owner publishes after merging.
