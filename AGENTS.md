# AGENTS.md

This file provides guidance to coding agents (Claude Code, etc.) when working with code in this repository.

## What this is

This is **not** a software project — it's a conference talk: a ~50-minute Reveal.js slide deck about upgrading Spring Boot 4.1 (Application Advisor, Java EOL timelines, Spring LTS, live SBOM/Trivy demos). Presenter is DaShaun Carter. There is no build, no test suite, and no application code — content lives entirely in Markdown.

## Running the deck

```bash
jwebserver -d "$(pwd)/docs" -p 8000   # JDK 18+ built-in static server
# open http://localhost:8000 — press S for speaker view (notes + timer + next slide)
```

The live demos in `upgrade-demos.md` depend on an on-stage toolchain — `jwebserver`, HTTPie (`http`), and `trivy` — that must be on `PATH` before presenting. Java version is pinned in `.sdkmanrc` (`java=25.0.3-librca`); run `sdk env` to activate.

## How the slides are wired

`docs/index.html` is the shell. Each top-level talk section is a separate Markdown file loaded via a `<section data-markdown="…">` element, in this presentation order:

`intro.md → java-eol-crunch.md → spring-lts-support.md → spring-boot-41-preview.md → application-advisor.md → upgrade-demos.md → outro.md`

To add or reorder a section, edit the list of `<section>` elements in `index.html` — adding a `.md` file alone does nothing until it's referenced there.

## Slide-authoring conventions (set by the `data-separator-*` attributes in index.html)

- **Vertical slides** within a file are split on a line containing only `---`.
- **Horizontal section breaks** use form-feed (`^\f`) — currently unused, since each file is already its own horizontal section.
- **Speaker notes** start on a line beginning with `Notes:` and run to the next separator. These are the presenter's verbatim script and timing cues — preserve them when editing.
- **Per-slide background** is set with an HTML comment as the first line: `<!-- .slide: data-background-color="#6db33f" -->`.

Background-color palette (themed in the `<style>` block of `index.html`):

| Slide type | Color |
|---|---|
| Title | `#6db33f` (Spring green) |
| Deep dive / details | `#191e1e` (dark gray) |
| Summary / outro | `#6db33f` (Spring green) |

Styling is custom CSS in `index.html` over the `simple` Reveal theme + `monokai` highlight theme — there is no separate stylesheet to edit. `docs/reveal.js/` is the vendored Reveal.js distribution; treat it as a dependency and do not hand-edit it.

## Content notes

- Slide content cites specific dates, figures, and blog URLs (e.g. the "482 security reports in April" anchor, the 2029–2032 Java EOL window). When editing, keep these factual claims consistent across `intro.md` and the section that expands on them.
- Live demos reference sibling repos by path: `~/fun/dashaun-tanzu/saa-cves-2-6-trivy-demo` (Trivy CVE scan) and `~/fun/dashaun/spring-boot-4-buildpacks-sbom` (SBOM + buildpacks). These are not part of this repo.
- `README.md` holds the canonical per-section timing breakdown (totals ~50 min) and the source-blog/reference URLs behind the slide claims — consult it when adjusting pacing or verifying citations.
