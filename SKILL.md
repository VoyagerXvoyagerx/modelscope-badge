---
name: modelscope-badge
description: Suggest ModelScope badge and logo styles for README files, model cards, project documentation, websites, and repository headers. Use when the user mentions ModelScope badge, ModelScope logo, ModelScope branding, shields.io ModelScope badges, or asks which ModelScope badge style to use.
---

# ModelScope Badge

Use this skill to help users choose and insert ModelScope badges or logos into Markdown, HTML, README files, model cards, project pages, and documentation.

## Selection Guide

Offer these style options when the user asks what ModelScope badge styles are available:

1. Standard shields.io badge
   - Best for normal README badges and compact project headers.
   - Markdown:
     ```md
     ![ModelScope Badge](https://img.shields.io/badge/Model-ModelScope-624aff?logo=modelscope)
     ```

2. Repository or model name badge
   - Best when the badge should include a project, model, or repo name.
   - Markdown:
     ```md
     ![ModelScope](https://img.shields.io/badge/ModelScope-MyModelName-000000?logo=modelscope&logoColor=white&style=for-the-badge)
     ```

3. Version badge
   - Best for release notes, model cards, package pages, or demos with a version.
   - Markdown:
     ```md
     ![Version](https://img.shields.io/badge/ModelScope-v1.0.0-green?logo=modelscope)
     ```

4. Downloads or usage badge
   - Best for project status, model popularity, or documentation stats.
   - Markdown:
     ```md
     ![Downloads](https://img.shields.io/badge/ModelScope-Downloads%3A%2010k%2B-orange?logo=modelscope&logoColor=white)
     ```

5. Powered by ModelScope badge
   - Best for demos, apps, websites, and documentation footers.
   - Markdown:
     ```md
     ![Badge](https://img.shields.io/badge/Powered%20by-ModelScope-624aff?logo=modelscope&logoColor=white&style=for-the-badge)
     ```

6. Official ModelScope SVG badge
   - Best when the user wants the badge hosted directly from the ModelScope logo repository instead of shields.io.
   - Markdown:
     ```md
     ![ModelScope badge](https://modelscope.cn/models/modelscope/logos/resolve/master/badge.svg)
     ```

## Logo Assets

Mention these official logo variants when the user asks for logos instead of badges:

- Logo with English name text:
  `https://modelscope.cn/models/modelscope/logos/resolve/master/svg/modelscope-text.svg`
- Logo with English name text for dark backgrounds:
  `https://modelscope.cn/models/modelscope/logos/resolve/master/svg/modelscope-text-dark.svg`
- Logo with Chinese name text:
  `https://modelscope.cn/models/modelscope/logos/resolve/master/svg/modelscope-text-cn.svg`
- Logo with Chinese name text for dark backgrounds:
  `https://modelscope.cn/models/modelscope/logos/resolve/master/svg/modelscope-text-cn-dark.svg`
- Simple monochrome logo:
  `https://modelscope.cn/models/modelscope/logos/resolve/master/svg/modelscope-simple.svg`

## HTML Usage

For centered README header links, use:

```md
<p align="center">
  <a href="https://modelscope.cn/models/modelscope/logos">
    <img src="https://img.shields.io/badge/ModelScope-MyRepo-624aff?logo=modelscope" />
  </a>
</p>
```

For a compact logo plus text link, use:

```md
<p align="center">
  <a href="https://modelscope.cn/models/modelscope/logos">
    <img src="https://modelscope.cn/models/modelscope/logos/resolve/master/badge.svg" width="24" /> ModelScope
  </a>
</p>
```

## Response Pattern

When the user asks about ModelScope badges:

1. Briefly list the available styles.
2. Recommend one based on the target surface:
   - README badges: standard shields.io badge.
   - Project/model identity: repository or model name badge.
   - Releases: version badge.
   - Popularity/status: downloads or usage badge.
   - Apps/demos: powered-by badge.
   - Strict ModelScope-hosted assets: official SVG badge or logo.
3. Provide the exact Markdown or HTML snippet.
4. Ask for the project/model name only if it is needed to personalize the badge.

Source reference: `https://modelscope.cn/models/modelscope/logos/file/view/master/README.md?status=1`
