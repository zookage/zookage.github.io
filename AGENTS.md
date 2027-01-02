---
published: false
---

# AGENTS.md

This repository contains the Jekyll sources for [zookage.org](https://zookage.org/). Write site content in English and use the project name ZooKage.

## Editing the site

- Keep first-run instructions in `docs/quick-start.md`, cluster usage and configuration in `docs/guide.md`, image builds in `docs/build-image.md`, and task-specific examples in `docs/tips/`.
- For new documentation pages, follow the existing `layout: page`, `title`, and extensionless `permalink` front matter. Link to the permalink from `index.md`. For top-level navigation, add the source path to `header_pages` in `_config.yml`.
- Preserve existing URLs. When changing Guide headings, check the table of contents, incoming links, and legacy redirects in `docs/tools.html` and `docs/configuration.html`.
- Edit shared templates in `_includes/` and styles in `assets/css/zookage.scss`. Leave generated output in `_site/` and installed dependencies in `vendor/` out of commits.

## Checking ZooKage examples

- Verify commands, defaults, and file paths against the [ZooKage repository](https://github.com/zookage/zookage) at the tag used by the Quick Start clone command.
- In console examples, use `$` for commands run on the host and `zookage@client-node-0:~$` for commands run inside the client pod.
- For release updates, check version references and GitHub links across `docs/`. Verify image tags against `images` in the release's `kubernetes/values.yaml` because image suffixes can differ from the release tag.

## Validation

- From this repository's root, run `./bin/start.sh` with Docker and preview the site at <http://localhost:4000/>. Restart the server after editing `_config.yml`.
- For a one-time build with the project's gems installed, run `bundle exec jekyll build`.
- Check the rendered pages, code blocks, internal links, and affected redirects.
