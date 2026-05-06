# Visionmint

Personal tooling for managing my own Etsy shop, which sells Google Workspace automation templates (Google Sheets + Apps Script).

## What it does

Visionmint is a small set of agent-driven scripts I run on my own machine to reduce the manual overhead of running a digital products shop on Etsy. It helps me:

- Pull and summarize my own shop's analytics (views, favorites, conversions)
- Draft listing copy and tag suggestions for products I'm preparing to publish
- Generate weekly sales summary reports from my Etsy transactional emails
- Maintain a backlog of product ideas in a Google Sheet

It is **single-shop, single-user, personal-use only.** No public-facing UI, no third-party seller features, no aggregation of other shops' data, no buyer-facing functionality.

## Stack

- **Agent layer:** Locally-run Claude-powered agent that orchestrates the daily workflow
- **Google Workspace I/O:** [`gws` CLI](https://github.com/googleworkspace/cli) for Gmail, Sheets, and Drive
- **Etsy I/O:** Etsy Open API v3 (read-only on my own shop) plus parsing my own Etsy transactional emails via Gmail
- **Research inputs:** Reddit (personal use, rate-limited), eRank (manual lookup)

## Scope of Etsy API use

The Etsy integration is scoped strictly to my own shop:

- Read my own listings and performance data
- Read my own shop's receipts for sales reporting
- Draft listing creation calls that I review before executing

No competitor data, no aggregation, no resale of data, no service offered to other sellers.

## Status

Active personal development. Not a product. Not for sale. Not seeking users.
