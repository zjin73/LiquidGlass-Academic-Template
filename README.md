# Markdown-Driven Academic Website Template
[![Live Demo](https://img.shields.io/badge/Live_Demo-007AFF?style=for-the-badge&logo=safari&logoColor=white)](https://zjin73.github.io/LiquidGlass-Academic-Template/)

[![Use this template](https://img.shields.io/badge/Use_this_template-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zjin73/LiquidGlass-Academic-Template/generate)

[![Share on X](https://img.shields.io/badge/Share_on_X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=LiquidGlass%20Academic%20Template&url=https%3A%2F%2Fgithub.com%2Fzjin73%2FLiquidGlass-Academic-Template)


A lightweight, responsive academic website template for GitHub Pages. The project uses plain HTML, CSS, JavaScript, and structured Markdown content without a runtime framework or database.

The visual system includes a Liquid Glass interface, responsive desktop/mobile layouts, publication filtering, automatically collected keyword filters, Markdown-rendered content sections, and lightweight motion with reduced-motion support.

## Maintenance

Routine updates should be made under `content/`. Each website module has one
Markdown file and, when needed, one sibling `media/` folder. Multi-entry files
use `<!-- ITEM -->` blocks; add the newest block immediately below
`<!-- CONTENT START -->`.

After editing content, run:

```bash
python3 scripts/build_content.py
```

The command validates fields, paths, UTF-8 encoding, publication metadata, and
local media before rebuilding `assets/data/bundle.js`. It also writes
content-derived versions for the bundle, CSS, and JavaScript into `index.html`,
preventing stale mixed-version pages while retaining fast browser caching.

See [`content/MAINTENANCE.md`](content/MAINTENANCE.md) for the complete Chinese/English maintenance guide, allowed publication values, folder conventions, examples, and the pre-publish checklist.

## Project structure

```text
├── index.html
├── assets/                  # Styles, scripts, generated bundle, shared files
├── content/                 # Markdown-first content maintenance
│   ├── <module>/<module>.md # One editable file per module
│   └── <module>/media/      # Optional local images and PDFs
├── scripts/                 # Validation and bundle generation
└── .github/workflows/       # Automatic content build
```

## Reuse

This template may be used, copied, adapted, and redistributed for personal, academic, or organizational websites. Replace the content and media with your own material, retain the included license notice, and review all links before publishing.

Released under the [MIT License](LICENSE).
