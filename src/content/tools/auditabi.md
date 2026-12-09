---
title: Auditabi
description: Hosted audit tool for Power BI projects that checks semantic models, Power Query, and reports, with optional AI-assisted review.
url: https://auditabi.com/
docs_url: https://auditabi.com/how-it-works
category: semantic-modeling
type: web-app
tags: [audit, dax, power-query, pbip, tmdl, ai]
pricing: freemium
source: proprietary
maintainer: vendor
author: Auditabi
language: TypeScript
status: ga
added: 2026-12-09
---

## What it does

Auditabi audits Power BI project definitions with static checks covering DAX, relationships, Power Query, and report layout. Findings identify affected objects and provide guidance. An optional paid AI review proposes DAX and M changes, which the service checks before presenting them for review.

## Why use it

Use the free, accountless audit to review a project without installing a local tool. Paid plans add features such as AI review, impact analysis, and reports; a Team plan also offers a CLI for CI pipelines. Findings and suggested fixes still need review before being applied.

The model definition is sent to Auditabi's server. Imported-data caches are filtered in the browser, but data entered directly in the model can be included in the definition. An optional AI review also sends model metadata to an AI provider; see the service's security documentation before uploading sensitive projects.

## Getting started

Save the model as a Power BI project in Power BI Desktop, then upload the project folder or a ZIP at the free audit page. A single `.tmdl` file can be used for model checks; include the `.Report` folder for report checks. Auditabi does not directly audit `.pbix` files or modify the original model.
