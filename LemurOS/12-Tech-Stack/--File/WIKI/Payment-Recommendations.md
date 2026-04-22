---
title: "Payment Tool Recommendations"
type: guide
folder: "12"
tags: [tech-stack, payments, tools, finance]
created: 2026-04-22
last-updated: 2026-04-22
version: "1.0"
status: active
owner: Owner
---

# Payment Tool Recommendations

[[Lemur OS — Master Index]] · [[Tool-Stack-Overview]] · [[Invoicing-and-Payments]]

---

## Evaluation

| Tool | Best For | Pros | Cons | Fees |
|------|---------|------|------|------|
| **Stripe** ⭐ | Card on file + auto-charge | Best developer ecosystem; great integrations; automatic retries on failed payments | 1.4% + 20p per transaction (EU cards) | Per transaction |
| **GoCardless** ⭐ | Direct debit recurring clients | Low fees; set and forget; ideal for recurring £100+/month clients | Slower (3 day settlement); needs client mandate | 1% + 20p per transaction |
| **Square** | In-person + online | Good hardware; easy setup | Higher online fees than Stripe | 1.75% card present; 2.5% online |
| **SumUp** | Phase 1 occasional card payments | Low upfront cost; simple | Not suited to recurring billing | 1.69% per transaction |
| **Bank transfer** | One-off large jobs | Zero fees | Manual chasing; slow | Free |

---

## Recommendation

**Recurring clients (card):** Stripe — integrate with scheduling tool for auto-charge on job completion.
**High-value recurring clients (£100+/month):** GoCardless direct debit — lowest friction and lowest fees.
**One-off / EOT jobs:** Stripe online payment link or bank transfer.

**Do not use cash as a primary payment method.** It creates accounting risk and is difficult to track.

---

## Setup Priority

1. Stripe account — connect to scheduling tool and invoicing software
2. Add card collection to client onboarding flow (collect at booking, charge after clean)
3. Set up GoCardless for any client paying £100+/month
4. Configure automatic invoice + receipt emails

[[Lemur OS — Master Index]]
