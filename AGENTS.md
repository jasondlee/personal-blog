# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Project Overview

Personal blog built with **Quarkus Roq** (a Quarkus-based static site generator). Content is written in AsciiDoc, templates use Qute, and the site deploys to GitHub Pages.

## Development Commands

```bash
./mvnw quarkus:dev          # Dev server at http://localhost:8080 (live reload)
./mvnw clean package        # Build static site → target/roq/
./mvnw test                 # Run tests (validates all pages generate successfully)
```

`mvn compile test-compile` is the required Java verification command after Java or Maven changes. There is no separate linter, `eslint`, or `tsc` configuration.

**Maven profiles:**
- `-Psnapshot` — overrides Roq to version `2.1.7`
- `-Pnative` — enables GraalVM native image build

## Architecture

### Content → Template → Static Site Pipeline

1. **Content** (`content/posts/YYYY/<slug>/index.adoc`) — AsciiDoc posts with YAML frontmatter
2. **Data** (`data/*.yml`) — structured data mapped to Java records via `@DataMapping`
3. **Templates** (`templates/`) — Qute layouts and partials render content + data into HTML
4. **Extensions** (`src/main/java/ee/jasondl/blog/Extensions.java`) — custom Qute template methods
5. **Web assets** (`src/main/resources/web/app/`) — CSS and JavaScript are bundled by Quarkus Web Bundler
6. **Static output** — Roq generates the final site to `target/roq/`

### Blog Post Frontmatter

```yaml
---
title: "Post Title"
date: 2025-01-15
tags: [Java, Quarkus]
type: post
link: /:year/:slug
status: published
image: optional-image.jpg
series: "Optional Series Name"
seriesOrder: 1
---
```

Posts live in `content/posts/YYYY/<slug>/index.adoc`. Images referenced by `image:` go in the same directory.

### Data Mappings (`data/*.yml` → Java Records or direct template data)

YAML files in `data/` are mapped to Java records annotated with `@DataMapping`:

| File | Record | Template access |
|------|--------|-----------------|
| `links.yml` | `Links(List<Link> list)` | `{global:links.list}` |
| `publications.yml` | `Publications(List<Publication> list)` | `{global:publications.list}` |
| `whatiuse.yml` | `WhatIUse(List<Tech> techs)` | `{global:whatiuse.techs}` |
| `whatido.yml` | accessed directly in template | `{cdi:whatido}` |
| `whativedone.yml` | accessed directly in template | `{cdi:whativedone}` |
| `buttons.json` | accessed directly by the home page | home-page button data |

### Template Extensions (`Extensions.java`)

Static methods available in all Qute templates:

- `{date.format("EEEE, MMM d, YYYY")}` — format dates via `SimpleDateFormat`
- `{html.removeToc()}` — strip `<div id="toc">` from rendered HTML (uses jsoup)
- `{post.excerpt(150)}` — word-limited plain-text excerpt from post content; has retry logic for a race condition where `content()` can return empty
- `{page.homePageLink("#section")}` — generates `#section` on home page, `/path#section` on other pages

### Template Layouts

- `base.html` — main site layout (nav, footer, SEO meta, GA4 analytics, jQuery, highlight.js)
- `post.html` — blog post layout (extends `base`); URL pattern `/:year/:month/:day/:slug`
- `tag.html` — tag listing with pagination
- `none.html` — raw content passthrough (no layout wrapper)
- `redhat.ftl` — legacy FreeMarker feed template for Red Hat-related technologies

The Roq OG-card plugin is configured in `src/main/resources/application.properties` for the `posts` collection and writes generated cards below `/og`.

### Tests

`RoqSiteTest.java` uses `@QuarkusTest` + `@RoqAndRoll`. The test method body is empty — the `@RoqAndRoll` annotation triggers full site generation during test setup, validating that pages render without errors.

### Styling

Tailwind CSS is provided by `quarkus-web-bundler-tailwindcss`. Custom assets are split across:
- `src/main/resources/web/app/css/main.css` — base layout and typography
- `src/main/resources/web/app/css/navigation.css` — sticky navigation and mobile menu
- `src/main/resources/web/app/css/colors.css` — color utilities
- `src/main/resources/web/app/css/darkmode.css`, `admonitions.css`, and `tables.css` — specialized styles
- `src/main/resources/web/app/main.js` and `js/` — site behavior and syntax-highlighting helpers

### Deployment

The active GitHub Actions workflow is `.github/workflows/deploy.yml`. It triggers on pushes to `master` or manual dispatch, uses `quarkiverse/quarkus-roq@v1` to build, and deploys with `actions/deploy-pages`. The older Jekyll workflow is disabled and is not the build path.

### Configuration

- `src/main/resources/application.properties` — production site URL/time zone, AsciiDoc, Web Bundler, and OG-card settings
- `config/application.properties` — local dev override (sets `site.url=http://localhost:8080`)

## Key Dependencies

- **Java**: 21
- **Quarkus Platform**: 3.40.1
- **Quarkus Roq**: 2.1.9
- **Quarkus Web Bundler**: 3.0.0
- **jsoup**: managed by the Quarkus BOM (HTML manipulation in `Extensions.java`)
- **highlight.js**: 11.12.0 (provided dependency for syntax highlighting)
- **highlightjs-copy**: 1.0.6 (provided dependency)
- **Font Awesome**: 7.3.1 (provided dependency)

## Roq Plugins (configured in pom.xml)

- **asciidoc-jruby** — AsciiDoc rendering
- **aliases** — URL alias/redirect support
- **sitemap** — automatic sitemap.xml generation
- **lunr** — client-side search index generation
- **series** — blog post series grouping via `series`/`seriesOrder` frontmatter
