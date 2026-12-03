---
sidebar_position: 10
---

# Invoicing

Create, send, and manage invoices and estimates with support for multiple currencies, taxes, and discounts.

## Invoice Features

- **Custom invoice numbers** with auto-increment
- **Multiple line items** with quantity, rate, and description
- **Tax calculations** (single or dual tax rates)
- **Discount support** (percentage or fixed amount)
- **PDF generation** for email and download
- **Email delivery** directly from the platform
- **Status tracking** from draft to paid
- **Multi-currency** support

## Invoice Lifecycle

```
DRAFT → SENT → VIEWED
          │       │
          └───────┴──→ PARTIALLY_PAID, FULLY_PAID or OVERPAID
                       (set from the amount paid against the total)

Any status → VOID (cancelled)
```

| Status           | Meaning                                     |
| ---------------- | ------------------------------------------- |
| `DRAFT`          | Created, not sent yet                       |
| `SENT`           | Sent to the client                          |
| `VIEWED`         | The client opened the invoice's shared link |
| `PARTIALLY_PAID` | Payments cover part of the total            |
| `FULLY_PAID`     | Payments cover the total                    |
| `OVERPAID`       | Payments exceed the total                   |
| `VOID`           | Cancelled                                   |

A payment can arrive before the client opens the link, so an invoice can go
from `SENT` straight to a paid status, and one payment of the full amount goes
straight to `FULLY_PAID`. When payments are deleted until nothing is paid, a
paid invoice goes back to `VIEWED`.

## Invoice Items

Each invoice contains line items:

| Field           | Description                 |
| --------------- | --------------------------- |
| `description`   | Item/service description    |
| `quantity`      | Number of units             |
| `price`         | Rate per unit               |
| `totalValue`    | quantity × price            |
| `applyTax`      | Apply tax to this item      |
| `applyDiscount` | Apply discount to this item |

### Item Types

Invoices can itemize different sources:

| Type            | Description                 |
| --------------- | --------------------------- |
| **By Task**     | Bill for tracked tasks      |
| **By Employee** | Bill for employee hours     |
| **By Project**  | Bill for project milestones |
| **By Expense**  | Reimburse marked expenses   |

## Estimates

Estimates use the same system with `isEstimate: true`:

- Create estimates for potential work
- Send estimates to clients for approval
- Convert approved estimates into invoices
- Track estimate acceptance rates

Estimates have statuses of their own: `DRAFT`, `SENT`, `VIEWED`, `ACCEPTED`,
`REJECTED` and `VOID`.

## Permissions

| Action                | Permission       |
| --------------------- | ---------------- |
| View invoices         | `INVOICES_VIEW`  |
| Create/edit invoices  | `INVOICES_EDIT`  |
| View estimates        | `ESTIMATES_VIEW` |
| Create/edit estimates | `ESTIMATES_EDIT` |

## Related Pages

- [Invoice Creation Tutorial](/tutorials/invoice-creation-tutorial) —
  step-by-step walkthrough
- [Invoice Endpoints](/api/invoice-endpoints) — invoice API reference
- [Estimate Endpoints](/api/estimate-endpoints) — estimate API reference
- [Accounting Templates](/features/accounting-templates) — invoice and estimate
  layouts
- [Payments](/features/payments) — payment recording
- [ERP Overview](/features/erp-overview) — ERP module overview
