# ARP.software Composer Registry
===========================

This is a private [Composer](https://getcomposer.org/) registry for ARP.software modules, powered by [Satis](https://github.com/composer/satis).

Contains:
- `arpsw/core-module` — Foundation: shared Filament infrastructure, users, roles, permissions, media, tags, activity log
- `arpsw/ai-module` — AI agent system built on the neuron framework
- `arpsw/hrm-module` — Human Resource Management: employees, contracts, documents, competencies
- `arpsw/guidelines-skills` — Coding guidelines as AI skills for Laravel Boost
- `arpsw/beacon-protocol`: Ed25519 message signing and the report schema for Beacon
- `arpsw/beacon-module`: abandoned. Beacon is part of `arpsw/core-module` since 1.3.0; existing versions stay installable for hosts that have not upgraded yet

To use this, add to your `composer.json`:

```json
"repositories": [
    {
        "type": "composer",
        "url": "https://arpsw.github.io/packages/"
    }
]
```

Authentication is required to download the source packages. Run this once on your machine:

```bash
composer config --global github-oauth.github.com YOUR_GITHUB_TOKEN
```

This writes to `~/.composer/auth.json` and works automatically inside DDEV as well.

Head over to https://arpsw.github.io/packages/ to browse available packages.

## Releasing a version

A tag alone does not publish a version. The registry lists a tagged version only once the tag has a published GitHub release with release notes:

1. Push the tag. It must start with `v`, e.g. `v1.6.0`; a release on a tag without the prefix is held back.
2. Publish a GitHub release for that tag with release notes, in the GitHub UI or with `gh release create v1.6.0 --notes-file notes.md`. Prereleases count as releases.

Draft releases and releases with empty notes are held back. Every build lists the held-back versions, with the reason, in its job summary. Publishing, unpublishing, editing or deleting a release in a package repository triggers a registry build, so notes added to an empty release publish the version within minutes. A release for a tag that predates this trigger in its package starts no build: it appears with the next build (nightly, or run "Build Satis" by hand). `dev-main` is not affected: it still follows every push to `main`.

Release announcements in Slack and the release notes pages on Confluence are handled by the private `arpsw/github-notifier` repository, which the package repositories notify on every release event.

**NOTE**: The actual registry is published to the [gh-pages](https://github.com/arpsw/packages/tree/gh-pages) branch via GitHub Actions. It is rebuilt on every push to `main` of this repository, when a package repository dispatches a rebuild (on pushes to its `main` and when a release is published, unpublished, edited or deleted), nightly, and on a manual run of the "Build Satis" workflow.
