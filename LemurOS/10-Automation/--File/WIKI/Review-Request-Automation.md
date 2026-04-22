---
title: "Review Request Automation"
type: guide
folder: "10"
tags: [automation, reviews, quality, marketing]
created: 2026-04-22
last-updated: 2026-04-22
version: "1.0"
status: active
owner: VA
---

# Review Request Automation

[[Lemur OS — Master Index]] · [[Automation-Overview]] · [[SOP-Client-Feedback-Collection]]

---

## The 2-Step Review Flow

### Step 1 — Post-Clean Check-In (2h after job complete)

**Trigger:** Job marked complete in scheduling tool + 2 hour delay
**Message:**

> "Hi [Name], your home has been freshened up by the Lemur team 🍋 Hope everything looks perfect — if anything isn't quite right, just reply here and we'll sort it straight away!"

**If client replies positively** (or does not reply negatively within 30 min) → trigger Step 2.
**If client replies with a complaint** → suppress Step 2, flag for [[SOP-Complaint-Receipt]].

---

### Step 2 — Review Request (30 min after positive/no response)

**Trigger:** No complaint received after Step 1
**Message:**

> "So glad to hear it! 🍋 If you have 2 minutes, a Google review would mean the world to us — it helps other families find us.
> [Google Review Link]
> Thank you!"

---

## Suppression Rules

Do NOT send a review request if:
- Client responded with a complaint in Step 1
- Client has received a review request in the last 60 days
- Client has already left a Google review (check manually monthly)
- Client has an open complaint or unresolved issue

---

## Tool Options

| Approach | Tool | Complexity |
|---------|------|-----------|
| Simple | Scheduling tool built-in sequence | Low |
| More control | Zapier: job complete → delay → WhatsApp | Medium |
| Full CRM | CRM pipeline with conditional branches | High |

Start simple. A manual VA process (VA sends review request after checking for complaints) works fine at Phase 1–2 before full automation.

[[Lemur OS — Master Index]]
