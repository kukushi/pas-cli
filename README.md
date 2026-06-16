# Passo CLI (pso) AI Agent Skill

This repository contains the `pso-cli` AI agent skill for interacting with the Passo macOS local automation helper CLI (`pso`).

## Installation

Add this skill to your AI agent environment by running the following command:

```bash
npx skills add kukushi/pas-cli
```

## Features Supported

* Check vault status and lock state (`pso status`)
* Unlock vault via password (`pso unlock`)
* Search credentials/items (`pso item list`)
* Retrieve password and OTP values (`pso item get`, `pso read`)
* Render credential references in template files (`pso inject`)
* Execute commands with secrets injected into environment variables (`pso run`)

## Requirements

* **Passo App** must be running.
* **Passo CLI** (`pso`) must be installed (e.g., symlinked to `/usr/local/bin/pso`).
