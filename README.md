<div align="center">

# LiquidGlass Academic Template

**Apple Liquid Glass–inspired academic homepage for GitHub Pages**  
**苹果 Liquid Glass 液态玻璃风格、Markdown 驱动的个人学术主页模板**

<p>
  <a href="https://zjin73.github.io/LiquidGlass-Academic-Template/"><img alt="Live Demo" src="https://img.shields.io/badge/Live_Demo-Open_Website-007AFF?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <a href="https://github.com/zjin73/LiquidGlass-Academic-Template/generate"><img alt="Use this template" src="https://img.shields.io/badge/Use_This-Template-111827?style=for-the-badge&logo=github&logoColor=white"></a>
  <a href="content/MAINTENANCE.md"><img alt="Maintenance Guide" src="https://img.shields.io/badge/Maintenance-Guide-34C759?style=for-the-badge&logo=markdown&logoColor=white"></a>
  <a href="https://github.com/zjin73/LiquidGlass-Academic-Template/issues/new"><img alt="Report an issue" src="https://img.shields.io/badge/Report-Issue-FF9500?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<p>
  <a href="https://github.com/zjin73/LiquidGlass-Academic-Template/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/zjin73/LiquidGlass-Academic-Template?style=flat-square"></a>
  <a href="https://github.com/zjin73/LiquidGlass-Academic-Template/forks"><img alt="GitHub forks" src="https://img.shields.io/github/forks/zjin73/LiquidGlass-Academic-Template?style=flat-square"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-blue?style=flat-square"></a>
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Deploy-GitHub_Pages-222222?style=flat-square&logo=githubpages">
  <img alt="Markdown first" src="https://img.shields.io/badge/Content-Markdown_First-000000?style=flat-square&logo=markdown">
  <img alt="No framework" src="https://img.shields.io/badge/Framework-None-6B7280?style=flat-square">
</p>

[Live Demo](https://zjin73.github.io/LiquidGlass-Academic-Template/) · [Quick Start](#quick-start) · [Content Modules](#content-modules) · [Maintenance Guide](content/MAINTENANCE.md) · [中文说明](#中文说明)

</div>

---

## Overview

LiquidGlass Academic Template is a responsive, framework-free academic portfolio for researchers, students, and engineers. It combines an Apple Liquid Glass–inspired interface with a Markdown-first content workflow, so the website can be maintained without repeatedly editing HTML.

The template is published as a static site and works directly with GitHub Pages.

## Features

| Area | Included |
| --- | --- |
| Interface | Liquid Glass cards, responsive layout, light/dark theme, animated constellation background |
| Academic content | Profile, About, Statement, News, Publications, Presentations, Education, Experience, Teaching, Service, Open Source, Contact |
| Publications | Category and keyword filters, Abstract and BibTeX dialogs, paper/code links, optional local media |
| News | Compact sidebar list and full timeline modal |
| Content workflow | One Markdown file per module, validation script, static bundle generator |
| Extra pages | CV viewer and image viewer |
| Dependencies | Plain HTML, CSS, and JavaScript; no frontend framework or package manager required |

## Quick Start

### 1. Create your copy

Click **[Use this template](https://github.com/zjin73/LiquidGlass-Academic-Template/generate)**, then create a public repository. For a personal homepage, name it:

```text
YOUR_USERNAME.github.io
```

You can also clone this repository directly:

```bash
git clone https://github.com/zjin73/LiquidGlass-Academic-Template.git
cd LiquidGlass-Academic-Template
```

### 2. Replace the example content

Edit the Markdown files under [`content/`](content/). Start with:

- [Profile](content/profile/profile.md)
- [About](content/about/about.md)
- [News](content/news/news.md)
- [Publications](content/publications/publications.md)
- [Contact](content/contact/contact.md)

Put images, PDFs, posters, slides, and other local files in the corresponding module's `media/` folder.

### 3. Validate and build

```bash
python3 scripts/validate_content.py
python3 scripts/build_content.py
```

The build script generates `assets/data/bundle.js`, which is loaded by the website. Do not edit that generated file by hand.

### 4. Preview locally

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

### 5. Publish with GitHub Pages

Commit the edited Markdown files and the generated bundle, then push them to GitHub. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.

Your site will then be available at:

```text
https://YOUR_USERNAME.github.io/
```

For a project repository, the address is usually:

```text
https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/
```

## Content Modules

Each module has one primary Markdown file and may have its own `media/` directory.

| Module | File | Typical content |
| --- | --- | --- |
| Profile | [`content/profile/profile.md`](content/profile/profile.md) | Name, title, affiliation, avatar, social links |
| About | [`content/about/about.md`](content/about/about.md) | Biography and research interests |
| Statement | [`content/statement/statement.md`](content/statement/statement.md) | Research statement or personal introduction |
| News | [`content/news/news.md`](content/news/news.md) | Milestones, awards, papers, talks |
| Publications | [`content/publications/publications.md`](content/publications/publications.md) | Papers, authors, venues, links, abstracts, BibTeX |
| Presentations | [`content/presentations/presentations.md`](content/presentations/presentations.md) | Talks, posters, slides, replay links |
| Education | [`content/education/education.md`](content/education/education.md) | Degrees and institutions |
| Experience | [`content/experience/experience.md`](content/experience/experience.md) | Internships, employment, research roles |
| Teaching | [`content/teaching/teaching.md`](content/teaching/teaching.md) | Courses, tutorials, teaching materials |
| Service | [`content/service/service.md`](content/service/service.md) | Reviewing and academic service |
| Open Source | [`content/opensource/opensource.md`](content/opensource/opensource.md) | Projects, repositories, documentation |
| Contact | [`content/contact/contact.md`](content/contact/contact.md) | Email and location |

For exact field names, accepted values, media paths, and examples, read the **[Maintenance Guide](content/MAINTENANCE.md)**.

## Project Structure

```text
LiquidGlass-Academic-Template/
├── index.html                  # Main academic homepage
├── cv.html                     # CV/PDF viewer
├── image.html                  # Image viewer
├── content/                    # Markdown content and local media
│   ├── MAINTENANCE.md          # Complete editing guide
│   ├── profile/
│   ├── about/
│   ├── statement/
│   ├── news/
│   ├── publications/
│   ├── presentations/
│   ├── education/
│   ├── experience/
│   ├── teaching/
│   ├── service/
│   ├── opensource/
│   └── contact/
├── assets/
│   ├── css/                    # Visual styles
│   ├── js/                     # Website behavior
│   └── data/bundle.js          # Generated content bundle
├── scripts/
│   ├── validate_content.py     # Checks Markdown content
│   └── build_content.py        # Builds the static data bundle
├── LICENSE
└── README.md
```

## Updating the Website

The normal maintenance loop is:

1. Edit the relevant Markdown file.
2. Add local assets to that module's `media/` folder.
3. Run the validation and build scripts.
4. Preview locally.
5. Commit and push the Markdown, media, and generated `assets/data/bundle.js`.

This keeps content separate from layout and preserves the template's core structure.

## 中文说明

这是一个面向学生、研究人员与工程师的静态学术主页模板。网页本身使用原生 HTML、CSS 和 JavaScript，内容则集中存放在 `content/` 下的 Markdown 文件中。

推荐维护流程：

1. 在对应模块的 Markdown 文件中更新内容；
2. 将头像、论文配图、PDF、幻灯片或海报放入该模块的 `media/` 文件夹；
3. 运行 `python3 scripts/validate_content.py` 检查格式；
4. 运行 `python3 scripts/build_content.py` 生成网页数据；
5. 本地预览无误后提交到 GitHub，交由 GitHub Pages 发布。

字段格式、链接写法、图片与 PDF 路径、论文和演讲条目的完整示例，请查看 **[中文维护说明](content/MAINTENANCE.md)**。

## Share

<p>
  <a href="https://twitter.com/intent/tweet?text=LiquidGlass%20Academic%20Template%20%E2%80%94%20a%20Markdown-first%20academic%20website%20for%20GitHub%20Pages&url=https%3A%2F%2Fgithub.com%2Fzjin73%2FLiquidGlass-Academic-Template"><img alt="Share on X" src="https://img.shields.io/badge/Share_on-X-000000?style=flat-square&logo=x"></a>
  <a href="https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fzjin73%2FLiquidGlass-Academic-Template"><img alt="Share on LinkedIn" src="https://img.shields.io/badge/Share_on-LinkedIn-0A66C2?style=flat-square&logo=linkedin"></a>
  <a href="https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fzjin73%2FLiquidGlass-Academic-Template&title=LiquidGlass%20Academic%20Template"><img alt="Share on Reddit" src="https://img.shields.io/badge/Share_on-Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white"></a>
</p>

## License

Released under the [MIT License](LICENSE). You may use, modify, and redistribute the template with attribution.

If this template is useful, consider giving the repository a [star](https://github.com/zjin73/LiquidGlass-Academic-Template/stargazers).

---

<div align="center">

Built and maintained by [Zhiheng Jin](https://github.com/zjin73).

[Live Demo](https://zjin73.github.io/LiquidGlass-Academic-Template/) · [Use This Template](https://github.com/zjin73/LiquidGlass-Academic-Template/generate) · [Report an Issue](https://github.com/zjin73/LiquidGlass-Academic-Template/issues/new)

</div>
