# Meshtastic CodeRabbit Config

[![CLA assistant](https://cla-assistant.io/readme/badge/meshtastic/coderabbit)](https://cla-assistant.io/meshtastic/coderabbit)
[![Fiscal Contributors](https://opencollective.com/meshtastic/tiers/badge.svg?label=Fiscal%20Contributors&color=deeppink)](https://opencollective.com/meshtastic/)
[![Vercel](https://img.shields.io/static/v1?label=Powered%20by&message=Vercel&style=flat&logo=vercel&color=000000)](https://vercel.com?utm_source=meshtastic&utm_campaign=oss)

## Overview

This repo holds the org-wide [CodeRabbit](https://coderabbit.ai) review config for Meshtastic. CodeRabbit reads the `.coderabbit.yaml` here for every repo in the org that does not have its own ([central configuration](https://docs.coderabbit.ai/configuration/central)).

The goal is quiet reviews: comments that name a real defect, without the walkthrough extras, filler and nags CodeRabbit posts by default.

## What it sets

- Review comments report concrete defects only, in a terse tone.
- The walkthrough drops sequence diagrams, related PRs and issues, suggested labels and reviewers, effort estimates, review status and review info.
- No fortune messages, chat art or automatic chat replies.
- No unit-test generation, and no docstring, title or description pre-merge warnings.
- PRs from Renovate, Dependabot and GitHub Actions are not reviewed.

Repo-specific settings, such as path filters for generated code, belong in each repo's own config.

## How a repo uses it

- **No `.coderabbit.yaml`:** the repo gets this config as is.
- **Its own `.coderabbit.yaml`:** that file replaces this one entirely. Add `inheritance: true` at its top level to merge the two: the repo's values win, unset keys come from here, and lists are combined.

CodeRabbit must be installed on this repo for the central config to load. Its schema is v2; a `version: 3` file here is ignored.

## Changing a default

Open a PR against this repo. A change here affects every repo without its own config, so keep this file to settings that suit all of them.

## License

[GPL-3.0](LICENSE)
