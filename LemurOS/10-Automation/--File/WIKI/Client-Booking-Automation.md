---
title: "Client Booking Automation"
type: guide
folder: "10"
tags: [automation, client, booking]
created: 2026-04-22
last-updated: 2026-04-22
version: "1.0"
status: active
owner: VA
---

# Client Booking Automation

[[Lemur OS — Master Index]] · [[Automation-Overview]] · [[SOP-New-Client-Welcome]]

---

## Automation 1 — Booking Confirmation

**Trigger:** Job confirmed in scheduling tool
**Action:** Send message to client

> "Hi [Name]! Your [service type] is confirmed for [Day, Date] at [Time] 🍋
> Your cleaner [Name] will be with you then.
> Any questions? Just reply here!"

**Tool:** Scheduling tool built-in (Jobber / ZenMaid) or Zapier → WhatsApp Business

---

## Automation 2 — 24-Hour Reminder

**Trigger:** 24 hours before scheduled job
**Action:** Send reminder to client

> "Hi [Name], just a reminder that [Cleaner name] is coming to you tomorrow at [Time] 🍋
> If anything has changed, just let us know!"

**Tool:** Scheduling tool built-in

---

## Automation 3 — Day-of Morning Reminder

**Trigger:** Morning of job (8 AM)
**Action:** Send reminder to client (optional — use for new clients only)

> "Morning [Name]! Your Lemur clean is today at [Time]. See you soon 🍋"

---

## Automation 4 — Cleaner Job Notification

**Trigger:** New job assigned
**Action:** Notify cleaner with job details

Content to include:
- Client name and address
- Job type and duration
- Access instructions
- Any special notes

**Tool:** Scheduling tool push notification or WhatsApp

---

## Setup Notes

- All automations require the scheduling tool to have client mobile number stored
- WhatsApp Business API required for automated WhatsApp messages (set up via CRM or Twilio)
- Test every automation with a dummy booking before going live
- Monitor open/response rates monthly

[[Lemur OS — Master Index]]
