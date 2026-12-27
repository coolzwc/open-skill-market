---
name: plex-ai-setup
description: Guide a user through portable Plex AI installation and verify role delegation in Codex. Use when asked to set up or check Plex in a project.
version: 0.26.0
tags:
  - codex
  - multi-agent
  - developer-tools
author:
  name: pnetcloud
  url: https://github.com/pnetcloud
---

# Plex AI setup

## Instructions
Use this guide when a user wants to configure [Plex](https://github.com/pnetcloud/plex-ai) by [pNet](https://pnet.cloud/projects/plex-ai) for a trusted Codex project or verify an existing installation. This entry is a setup guide. The upstream portable skill supplies the coordinator, Python resolver and team definitions.

Confirm the project root, Python 3.11 or later and access to Codex with native subagent support. Check for an existing Plex plugin, a local Plex skill and a project preset. If Plex is already present, preserve the current installation method and skip extraction. For inspection requests, report what is installed without writing files.

## Installation

### Codex

Download the portable ZIP and SHA256SUMS from the [same release](https://github.com/pnetcloud/plex-ai/releases/tag/v0.26.0). Compare the digest before extraction. Stop on mismatch. In the approved project, with the verified archive in the current directory and no existing Plex installation, run the extraction command.

```bash
sha256sum plex-skill-v0.26.0.zip
```

```bash
test ! -e .agents/skills/plex && unzip -n plex-skill-v0.26.0.zip -d .agents/skills/
```

Reopen Codex and ask Plex to preview project setup with the PNet team. Review the proposed role files and managed instructions. Apply only with permission. Use BMad only when its required skills and runtime are available.

## Verify delegation

In a fresh chat, try this read-only request.

```text
$plex pro x2 auto Map the application entry points and test commands. Cite file paths. Do not edit files.
```

Check the cited paths against the project. Report which specialists actually ran, which checks passed and any missing capabilities. A configured role alone does not demonstrate a successful assignment.
