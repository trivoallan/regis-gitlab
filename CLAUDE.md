# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Mémoire transverse (constellation Regis)

Conventions de travail (auto-chargées) :
https://github.com/trivoallan/regis/tree/main/.agent/rules/
Contrat inter-repos, glossaire :
https://github.com/trivoallan/regis/tree/main/docs/memory-bank/constellation/
Lis `contract.md` AVANT toute modification touchant la sérialisation/consommation d'un report.
Ce CLAUDE.md ne contient que le spécifique à CE repo.

## What This Repository Is

A **reusable GitLab CI template** that runs [Regis](https://github.com/trivoallan/regis)
container-image security analysis on a merge request and posts the results back to the MR
(comment, labels, checklist). It is consumed by downstream projects via `include: remote`,
versioned independently from the Regis core. There is no application code — the logic lives
in the template YAML.

## Layout

- `templates/regis-mr.yml` — the reusable template (the entire pipeline logic).
- `examples/` — a sample `.gitlab-ci.yml` and `playbook.yaml` showing consumer setup.
- `README.md` — consumer-facing usage and required CI/CD variables.

## Pipeline stages (in `templates/regis-mr.yml`)

1. **request** (web trigger): creates a `regis/analyze/<ts>` branch + MR carrying the image URL.
2. **analyze** (MR event): runs `regis analyze --html` into `reports/`.
3. **report** (MR event): commits the report to the branch and posts to the MR (comment with
   the HTML report link, coloured labels from the playbook, checklist in the MR description).

## Conventions

- Releases are managed by **release-please** (`release-please-config.json`,
  `.release-please-manifest.json`) — do not bump versions or edit the changelog by hand.
- `@v1` is a floating major tag consumers pin against; the template's `@vN` ref and the
  `REGIS_IMAGE` tag are versioned independently.
- Required consumer variable: `GITLAB_TOKEN` (project/group access token, `api` scope), kept
  **Masked**.
