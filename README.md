
[![Live Demo](https://img.shields.io/badge/Live_Demo-007AFF?style=for-the-badge&logo=safari&logoColor=white)](https://zjin73.github.io/LiquidGlass-Academic-Template/)
[![Use this template](https://img.shields.io/badge/Use_this_template-238636?style=for-the-badge&logo=github&logoColor=white)](https://github.com/zjin73/LiquidGlass-Academic-Template/generate)
[![Share on X](https://img.shields.io/badge/Share_on_X-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/intent/tweet?text=LiquidGlass%20Academic%20Template&url=https%3A%2F%2Fgithub.com%2Fzjin73%2FLiquidGlass-Academic-Template)


<div align="center">

<h1>✨ Apple Liquid Glass · Academic Website Template</h1>

<p>
<b>苹果 Liquid Glass 液态玻璃风格 · 零框架 Markdown 驱动的个人学术主页模板</b><br/>
<i>A lightweight, responsive, Apple Liquid Glass–inspired academic portfolio for GitHub Pages — zero runtime framework, zero database, 100% Markdown-first.</i>
</p>

<p>
<img src="https://img.shields.io/badge/UI-Apple_Liquid_Glass-2563eb?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Liquid Glass UI"/>
<img src="https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-7c3aed?style=for-the-badge" alt="Zero Framework"/>
<img src="https://img.shields.io/badge/Modules-12_Markdown_Files-ec4899?style=for-the-badge&logo=markdown&logoColor=white" alt="12 Markdown Modules"/>
<img src="https://img.shields.io/badge/Theme-Light_%26_Dark-f59e0b?style=for-the-badge" alt="Light & Dark Theme"/>
<img src="https://img.shields.io/badge/CI-Auto_Bundle_%26_Validate-10b981?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-06b6d4?style=for-the-badge" alt="MIT License"/></a>
</p>

<p>
<a href="https://YOUR_USERNAME.github.io/YOUR_REPO/"><b>🚀 Live Demo</b></a> ·
<a href="https://github.com/YOUR_USERNAME/YOUR_REPO/fork"><b>🍴 Fork &amp; Deploy</b></a> ·
<a href="content/MAINTENANCE.md"><b>📖 Maintenance Guide (ZH/EN)</b></a> ·
<a href="https://github.com/YOUR_USERNAME/YOUR_REPO/issues/new"><b>🐛 Issues &amp; Ideas</b></a>
</p>

<p>
<b>📣 觉得好用？一键分享给更多科研同行 / Share this template:</b><br/>
<a href="https://twitter.com/intent/tweet?text=Check%20out%20this%20Apple%20Liquid%20Glass%20Academic%20Website%20Template%20-%20zero%20framework%2C%2012%20Markdown%20modules%2C%20GitHub%20Pages%20ready!&url=https://github.com/YOUR_USERNAME/YOUR_REPO"><img src="https://img.shields.io/badge/Share_on_X-000000?style=flat-square&logo=x&logoColor=white" alt="Share on X"/></a>
<a href="https://www.reddit.com/submit?url=https://github.com/YOUR_USERNAME/YOUR_REPO&title=Apple%20Liquid%20Glass%20Academic%20Website%20Template%20(Zero-Framework%2C%20Markdown-Driven)"><img src="https://img.shields.io/badge/Share_on_Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white" alt="Share on Reddit"/></a>
<a href="https://www.linkedin.com/sharing/share-offsite/?url=https://github.com/YOUR_USERNAME/YOUR_REPO"><img src="https://img.shields.io/badge/Share_on_LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="Share on LinkedIn"/></a>
<a href="https://news.ycombinator.com/submitlink?u=https://github.com/YOUR_USERNAME/YOUR_REPO&t=Apple%20Liquid%20Glass%20Academic%20Website%20Template"><img src="https://img.shields.io/badge/Hacker_News-FF6600?style=flat-square&logo=ycombinator&logoColor=white" alt="Share on Hacker News"/></a>
</p>

</div>

✨ Core Features Showcase

<table>
<tr>
<td width="50%" valign="top">
<h3>🧊 Liquid Glass Interface &amp; Micro-Motion</h3>
<ul>
<li>Full-width frosted glass capsule navbar with sliding active pill</li>
<li>Pointer-tracking specular card glare &amp; Apple spring hover curves</li>
<li>Interactive lightweight HTML5 Canvas constellation mesh</li>
<li>Dedicated Light &amp; Dark palettes with instant persistence</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>📚 Research-First Publication Engine</h3>
<ul>
<li>Category counters (<code>All</code> / <code>Journal</code> / <code>Conference</code> / <code>Preprint</code> / <code>Submitted</code>)</li>
<li><b>Dynamic Island</b> expandable keyword filter auto-collected from Markdown</li>
<li>Expandable <b>Abstract</b> &amp; one-click <b>BibTeX</b> copy drawers with toast feedback</li>
<li>Built-in SVG figure fallback + local image/PDF links</li>
</ul>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🖼️ Dedicated Viewers &amp; Timeline Modal</h3>
<ul>
<li><b>News Timeline Modal</b>: Face-in-face frosted timeline for all milestones</li>
<li><b>CV Viewer (<code>cv.html</code>)</b>: Clean A4 sheet PDF reader with download action</li>
<li><b>Image Gallery (<code>image.html</code>)</b>: Smooth view-transition full-screen zoom viewer</li>
<li>Responsive 2-column desktop/tablet layout &amp; clean mobile drawer</li>
</ul>
</td>
<td width="50%" valign="top">
<h3>⚙️ Automated CI Validation &amp; Bundling</h3>
<ul>
<li><code>scripts/validate_content.py</code> catches malformed fields, duplicate IDs &amp; broken media before publish</li>
<li><code>scripts/build_content.py</code> compiles all 12 modules into zero-latency <code>assets/data/bundle.js</code></li>
<li>Auto-writes content hashes into <code>index.html</code> to prevent stale mixed-version caching</li>
<li>GitHub Actions (<code>.github/workflows/build-content.yml</code>) runs automatically on every push</li>
</ul>
</td>
</tr>
</table>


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
