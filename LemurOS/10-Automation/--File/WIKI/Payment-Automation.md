---
title: "Payment Automation"
type: guide
folder: "10"
tags: [automation, payments, finance]
created: 2026-04-22
last-updated: 2026-04-22
version: "1.0"
status: active
owner: VA
---

# Payment Automation

[[Lemur OS — Master Index]] · [[Automation-Overview]] · [[Invoicing-and-Payments]]

---

## Automation 1 — Auto-Invoice on Job Completion

**Trigger:** Job marked complete
**Action:** Invoice auto-generated and sent to client email

**Setup:** Configure in invoicing tool (Xero / QuickBooks / FreshBooks) to auto-generate invoice when job status = complete.

---

## Automation 2 — Card Auto-Charge (Recurring Clients)

**Trigger:** Job marked complete
**Action:** Card on file charged automatically

**Tool:** Stripe or Square (via scheduling tool integration)

**Setup steps:**
1. Client provides card details at booking (stored securely via payment processor)
2. Scheduling tool set to auto-charge on job completion
3. Client receives automated receipt

Reduces debtor days to zero for recurring clients.

---

## Automation 3 — Payment Reminder (7 Days Overdue)

**Trigger:** Invoice unpaid 7 days after issue
**Action:** Automated reminder sent to client

**Message:**
> "Hi [Name], just a friendly reminder that your invoice of £[X] from [date] is due. If you've already sent payment, please ignore this — otherwise you can pay here: [payment link]. Thank you! 🍋"

**Tool:** Invoicing tool built-in (Xero, QuickBooks, FreshBooks all support this)

---

## Automation 4 — Failed Payment Alert

**Trigger:** Card charge fails
**Action:** Alert sent to VA + polite message to client

**VA alert:** "⚠️ Payment failed for [Client name] — [amount]. Please follow up."

**Client message (VA sends manually):**
> "Hi [Name], we had a small issue processing your payment of £[X]. Could you check your card details are up to date? Here's the link to update them: [link]. Thank you!"

---

## GoCardless (Direct Debit) Setup

For high-value recurring clients (£100+/month), direct debit via GoCardless removes all payment friction:
1. Client signs a mandate (link sent by VA)
2. Payments collected automatically on a set date
3. Client notified 3 days before each collection
4. Failed mandates trigger VA follow-up

[[Lemur OS — Master Index]]
