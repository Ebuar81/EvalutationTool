# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This repo contains **Lemur OS** — a complete Operational System for a residential cleaning business called Lemur Cleaning. It is structured as an Obsidian vault (`LemurOS/`) and is designed to be used internally to operate the business AND sold as a packaged product to other cleaning businesses.

There is no application code. All content is Markdown files.

## Vault Structure

All content lives under `LemurOS/`. The vault is designed to be opened in [Obsidian](https://obsidian.md) (free, desktop app).

**Internal file layout pattern** — every numbered module folder uses:
```
NN-Module-Name/
└── --File/
    ├── Raw/    ← unprocessed voice transcripts, raw notes (PLAUD recordings)
    └── WIKI/   ← structured, ready-to-use Obsidian pages
```

The `--` prefix causes `--File/` to sort to the top of each folder in Obsidian (hyphens sort before letters).

**Module map:**

| Folder | Content |
|--------|---------|
| `00-Dashboard` | Master Index (vault home page), KPI dashboards, templates |
| `01 Clients` | Client onboarding SOPs, referral system, re-engagement |
| `02-Staff` | Role profiles, org charts, hiring SOPs, staff handbook |
| `03-Finance` | Pricing model, contracts, invoicing policy, legal structure |
| `04-SOPs` | Cleaning execution protocols (Standard, Deep, EOT, Move-In) |
| `05-Quality` | Inspection SOP, quality scorecard, feedback collection |
| `06-Complaints` | Complaint triage, resolution decision tree, response templates |
| `07-Supplies` | Ordering process, stock thresholds, per-kit checklist |
| `08-Vehicles` | Fleet policy, daily vehicle check |
| `09-Subcontractors` | Vetting criteria, agreement template, onboarding checklist |
| `10-Automation` | Automation map, booking/review/payment automation guides |
| `11-Marketing` | Lead gen channels, Google Business, paid ads, content, referrals |
| `12-Tech-Stack` | Tool recommendations for scheduling, CRM, payments, HR |
| `13-Company-Structure` | Vision, mission, values, brand guidelines |
| `14-Scaling-Model` | 4-phase playbooks (Solo → Small Team → Multi-Team → 10+) |
| `15-OS-Packaging` | Product scope, pricing tiers, buyer personas, licensing, delivery |

**Entry point:** `LemurOS/00-Dashboard/Lemur OS — Master Index.md`

## Frontmatter Schema

Every `.md` file has YAML frontmatter:

```yaml
---
title: ""
type: [sop | role | kpi | playbook | guide | template | moc | policy | checklist]
folder: "00"–"15"
tags: []
created: YYYY-MM-DD
last-updated: YYYY-MM-DD
version: "1.0"
status: [draft | active | archived]
owner: [Owner | Team Lead | VA | Cleaner | All]
---
```

## Internal Linking

All cross-references use Obsidian wikilinks: `[[File-Name]]` or `[[File-Name|Display Text]]`. File names are globally unique across the vault so no path prefix is needed. Every file links back to `[[Lemur OS — Master Index]]` at the bottom.

## Adding or Editing Content

- New files go in the appropriate module's `--File/WIKI/` subfolder
- Raw transcripts or unprocessed notes go in `--File/Raw/`
- Follow the frontmatter schema above; set `status: draft` for new files
- Use `[[wikilinks]]` for all internal references — never relative file paths
- Update `last-updated` and `version` in frontmatter when editing existing files
- Log significant changes in `00-Dashboard/--File/WIKI/Changelog.md`

## Versioning

- Minor improvements: increment `version` within the file (e.g. `1.0` → `1.1`)
- OS-level releases: update `00-Dashboard/--File/WIKI/Changelog.md` with a new `## vX.X — YYYY-MM-DD` entry
- The OS is packaged and sold as a ZIP of this vault; see `15-OS-Packaging/--File/WIKI/Delivery-Method.md`

## Key Cross-Module Dependencies

- `04-SOPs` cleaning protocols are referenced from `05-Quality` (inspection) and `02-Staff` (cleaner onboarding)
- `03-Finance/Service-Pricing-Model.md` is referenced from `01 Clients` (quoting) and `15-OS-Packaging` (product pricing)
- `14-Scaling-Model` playbooks reference org charts in `02-Staff` and KPIs in `00-Dashboard`
- `10-Automation` references communication templates from `01 Clients` and `06-Complaints`
- `15-OS-Packaging` is the only module that references the OS as a product rather than an operational tool
