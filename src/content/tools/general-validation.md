---
title: General Validation
description: Hosted source-to-target data validation service for Microsoft Fabric migrations and pipelines, with validation executed in a Fabric workspace.
url: https://generalvalidation.com/
docs_url: https://docs.generalvalidation.com/
category: data-engineering
type: service
tags: [data-quality, testing, validation, migration, lakehouse, warehouse]
pricing: freemium
source: proprietary
maintainer: vendor
author: General Validation
status: ga
added: 2026-12-09
---

## What it does

General Validation compares source and target data for Fabric migrations and ongoing pipelines. Users define table pairs and tests for row counts, aggregates, keys, and values, then review the results in the hosted application. Supported inputs include Fabric Lakehouse and Warehouse tables, Lakehouse files, and selected external sources through Fabric connections or shortcuts.

## Why use it

Use it to check whether data agrees across pipeline stages or between a source and its Fabric replacement. Tests can be reused and run from a pipeline or through the service's API. According to the vendor, validation compute, rows, exact values, and mismatch evidence remain in the customer's Fabric tenant, while the hosted service stores configuration, run status, and pass/fail counts.

## Getting started

Start at the hosted app or subscribe through Microsoft Marketplace, sign in with a Microsoft work account, and set up an environment on a Fabric capacity. Pair source and target tables, choose tests, and run a validation. The first 100 runs are free; subsequent runs use pay-as-you-go pricing. Fabric capacity and relevant data access permissions are required.
