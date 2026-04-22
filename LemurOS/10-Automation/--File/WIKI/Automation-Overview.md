---
title: "Automation Overview"
type: guide
folder: "10"
tags: [automation, tech-stack, operations]
created: 2026-04-22
last-updated: 2026-04-22
version: "1.0"
status: active
owner: Owner
---

# Automation Overview

[[Lemur OS — Master Index]] · [[Client-Booking-Automation]] · [[Review-Request-Automation]] · [[Payment-Automation]]

> Automation frees up VA and Owner time. Every manual, repeating task is a candidate for automation. Build automations one at a time — measure the time saved.

---

## Automation Map

| Trigger | Action | Tool | Status |
|---------|--------|------|--------|
| Booking confirmed | Client confirmation message sent | Scheduling tool | Set up |
| 24h before clean | Client reminder sent | Scheduling tool | Set up |
| Clean marked complete | Post-clean check-in sent | CRM / WhatsApp | Set up |
| 3h after check-in (positive response) | Review request sent | CRM / Zapier | Set up |
| Invoice generated | Invoice emailed to client | Invoicing tool | Set up |
| Invoice 7 days overdue | Payment reminder sent | Invoicing tool | Set up |
| New enquiry via website | Acknowledgement sent + VA notified | CRM / Zapier | Set up |
| 30 days after first clean | Referral request sent | CRM | Set up |
| 60 days since last booking | Re-engagement message triggered | CRM | Set up |

---

## Recommended Tools for Automation

| Tool | Best For | Cost |
|------|---------|------|
| Zapier | Connecting apps (e.g. form → CRM → WhatsApp) | Free tier available |
| Make (Integromat) | Complex multi-step automations | Free tier available |
| Scheduling tool built-ins | Job confirmations, reminders | Included in tool |
| CRM built-ins | Follow-up sequences | Included in CRM |
| WhatsApp Business API | Mass messaging, automated replies | Via CRM or Twilio |

---

## Automation Build Priority

Build in this order (highest time-saving first):

1. Booking confirmation + reminder (saves VA 20 min/day)
2. Post-clean check-in + review request (saves 15 min/day)
3. Invoice auto-send + payment chase (saves 30 min/week)
4. New enquiry acknowledgement (saves 10 min/day)
5. Referral and re-engagement sequences (saves 1 hr/week)

---

## Automation Rules

- Every automated message must feel personal — use first names, avoid robotic language
- Every automation must have a human fallback — if the client replies unexpectedly, a human responds
- Review all automations quarterly — are they still relevant? Are clients responding well?
- Log any automation failures in [[Changelog]]

[[Lemur OS — Master Index]]
