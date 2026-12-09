---
title: pbiplint
description: Best-practice linter for Power BI projects that checks semantic models, reports, and Power Query locally or in CI/CD.
url: https://pbiplint.com
docs_url: https://pbiplint.com/rules/
repo_url: https://github.com/pbiplint/pbiplint
category: semantic-modeling
type: cli
tags: [tmdl, pbir, power-query, cicd, testing, community]
pricing: free
source: open-source
maintainer: community
author: The Data Practitioner
language: TypeScript
status: ga
added: 2026-12-02
---

## What it does

pbiplint checks Power BI projects for best-practice issues across TMDL semantic models, PBIR reports, and Power Query M. Its rules include ports of Microsoft's Best Practice Analyzer rules and PBI Inspector's report rules, alongside additional checks of its own. Some rules that require statistics from a live model are listed but cannot run against project files. Each rule has documentation explaining the finding and possible fixes.

## Why use it

Use the browser app for a local review without uploading project files, or run the CLI on your machine or in CI/CD. The CLI supports text, JSON, and SARIF output and uses exit codes that can be used to gate a pipeline. GitHub Actions and Azure Pipelines integrations are also available.

## Getting started

At the website, paste TMDL or select a PBIP, `.SemanticModel`, or `.Report` folder. With a supported Node.js version, run `npx pbiplint path/to/Project` or try the bundled example with `npx pbiplint --sample`. The CLI also offers a local MCP server via `npx pbiplint mcp`. See the rule documentation and CLI guide for configuration and usage details.
