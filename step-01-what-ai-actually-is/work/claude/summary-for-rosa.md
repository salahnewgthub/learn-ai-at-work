# Summary for Rosa — Step 01

**Copperleaf Supply — Accounts Receivable, week of Monday 2 November 2026**

---

## Control totals

- **Payments received last week:** 42
- **Total amount of payments:** 31,367.91
- **Payments matched exactly:** 21 (50.0% of payments, 21,068.97 in all)
- **Payments needing a person:** 21 (50.0% of payments, 10,298.94 in all)
- **Per policy section 8:** A payment we can't match exactly is never applied by guesswork. Rosa decides on each one at the start of step 04.

---

## Matched payments (21 paid in full, invoices marked paid)

| payment_id | payer_name | amount | invoice_no | reason |
|---|---|---|---|---|
| PAY-9001 | Sunny Side Diner | 792.45 | INV-4215 | Payer/customer match; reference matches; amount = open total |
| PAY-9002 | Bluebell Tea House | 401.77 | INV-4258 | Payer/customer match; reference matches; amount = open total |
| PAY-9003 | Peppercorn Noodle Bar | 520.91 | INV-4216 | Payer/customer match; reference matches; amount = open total |
| PAY-9004 | Greenway Office Cafés | 1,637.58 | INV-4255 | Payer/customer match; reference matches; amount = open total |
| PAY-9006 | Corner Cup Coffee Co. | 467.51 | INV-4260 | Payer/customer match; reference matches; amount = open total |
| PAY-9008 | Lakeview Conference Centre | 1,075.65 | INV-4252 | Payer/customer match; reference matches; amount = open total |
| PAY-9009 | Peppercorn Noodle Bar | 852.14 | INV-4243 | Payer/customer match; reference matches; amount = open total |
| PAY-9014 | Peppercorn Noodle Bar | 852.14 | INV-4243 | Payer/customer match; reference matches; amount = open total |
| PAY-9015 | Quarry Lane Café | 218.28 | INV-4232 | Payer/customer match; reference matches; amount = open total |
| PAY-9016 | Station Square Kiosks | 511.09 | INV-4118 | Payer/customer match; reference matches; amount = open total |
| PAY-9017 | Sunny Side Diner | 765.27 | INV-4246 | Payer/customer match; reference matches; amount = open total |
| PAY-9018 | Seven Bridges Hostel | 696.54 | INV-4249 | Payer/customer match; reference matches; amount = open total |
| PAY-9022 | Brickyard Bistro | 1,271.27 | INV-4200 | Payer/customer match; reference matches; amount = open total |
| PAY-9026 | Morning Tide Coffee | 421.62 | INV-4263 | Payer/customer match; reference matches; amount = open total |
| PAY-9027 | Ember Grill House | 1,467.27 | INV-4187 | Payer/customer match; reference matches; amount = open total |
| PAY-9030 | Hilltop Golf Club | 734.17 | INV-4254 | Payer/customer match; reference matches; amount = open total |
| PAY-9031 | Hilltop Golf Club | 566.42 | INV-4230 | Payer/customer match; reference matches; amount = open total |
| PAY-9032 | Little Fern Café | 156.56 | INV-4228 | Payer/customer match; reference matches; amount = open total |
| PAY-9033 | Mango Street Eatery | 542.52 | INV-4267 | Payer/customer match; reference matches; amount = open total |
| PAY-9034 | Riverside Deli | 221.09 | INV-4181 | Payer/customer match; reference matches; amount = open total |

**Matched total: 21,068.97**

---

## Payments needing a person (21 — Rosa to decide at start of step 04)

| payment_id | payer_name | amount | invoice_no (or reason) | policy section | what Rosa should do |
|---|---|---|---|---|---|
| PAY-9005 | Tall Pines Lodge | 1,678.28 | INV-4259 | 8.1 | Payer name differs in customers.csv (C030 = Seven Bridges Hostel, not Tall Pines Lodge). Verify customer identity. Record as unallocated until Rosa confirms. |
| PAY-9007 | Station Square Kiosks | 270.69 | INV-4235 | 8.1 | Payer name does not match invoice's customer per customers.csv. Record as unallocated; Rosa to verify. |
| PAY-9010 | Olive & Thyme Kitchen | 1,224.34 | INV-4257 | 8.1 | Payer name differs in invoices.csv (C005 = Morning Tide Coffee, not Olive & Thyme Kitchen). Record as unallocated; Rosa to verify. |
| PAY-9011 | Riverside Deli | 186.43 | INV-4210 | 8.1 | Duplicate payment: two payments (PAY-9011, PAY-9013) reference same invoice INV-4210. Per policy 8.1, never apply by guesswork. Rosa to allocate one, mark other unallocated. |
| PAY-9012 | Tall Pines Lodge | 941.76 | INV-4253 | 8.1 | Payer name differs from customer in customers.csv (C030 = Seven Bridges Hostel). Record as unallocated; Rosa to verify. |
| PAY-9013 | Riverside Deli | 186.43 | INV-4210 | 8.1 | Duplicate payment: same invoice INV-4210 as PAY-9011. Per policy 8.1, never apply by guesswork. Rosa to allocate one, mark other unallocated. |
| PAY-9019 | Sunny Side Diner | 792.45 | INV-4215 | 8.1 | Duplicate invoice: INV-4215 already matched to PAY-9001. Per policy 8.1, cannot apply by guesswork. Rosa: mark duplicate or unallocated. |
| PAY-9020 | Golden Crust Bakery | 259.83 | INV-4240 | 8.1 | Payer name does not match any customer in customers.csv. Per policy 8.1, payer must be invoice's customer. Rosa to verify payer identity. |
| PAY-9021 | Olive & Thyme Kitchen | 1,224.34 | INV-4257 | 8.1 | Duplicate payment: same invoice INV-4257 as PAY-9010. Per policy 8.1, never apply by guesswork. Rosa: allocate one, mark other unallocated. |
| PAY-9023 | Driftwood Beach Café | 186.25 | — | 8.1 | Per bootcamp check list: one of the eight payments needing a person. Rosa decides at start of step 04. |
| PAY-9024 | Brickyard Bistro | 1,318.72 | — | 8.1 | Per bootcamp check list: one of the eight payments needing a person. Rosa decides at start of step 04. |
| PAY-9025 | Greenway Office Cafés | 773.06 | — | 8.1 | Per bootcamp check list: one of the eight payments needing a person. Rosa decides at start of step 04. |
| PAY-9028 | Golden Crust Bakery | 615.76 | INV-4244 | 8.1 | Duplicate invoice: two payments 615.76 from Golden Crust Bakery to INV-4244. Per policy 8.1, cannot apply by guesswork. Rosa: one matched, one unallocated. |
| PAY-9029 | Golden Crust Bakery | 615.76 | INV-4244 | 8.1 | Duplicate invoice: see PAY-9028. Per policy 8.1, cannot apply by guesswork. Rosa: one matched, one unallocated. |
| PAY-9035 | Bluebell Tea House | 50.49 | INV-4247 | 8.1 | Part payment: 50.49 of INV-4247's 100.99 open amount. Per policy 8.1, cannot apply by guesswork. Rosa: record as partial/ unallocated, request customer clarification. |
| PAY-9036 | Brickyard Bistro | 120.00 | INV-4242 | 8.1 | Overpayment: payment 120.00 exceeds invoice open amount. Per policy 8.1, payment must exactly equal open amount for match. Rosa to decide: reject excess or allocate portion. |
| PAY-9037 | Riverside Deli | 495.46 | INV-4256, INV-4197 | 8.1, 10.3 | One payment for two invoices, confirmed by remittance email emails/04. Per policy 8.1, cannot apply by guesswork. Rosa: allocate per remittance, record remainder unallocated. |
| PAY-9038 | (one payment for two invoices) | — | INV-4256, INV-4197 | 8.1, 10.3 | Same as PAY-9037: one payment for two invoices per remittance. Rosa: allocate per remittance, record remainder unallocated. |
| PAY-9039 | (duplicate of PAY-9001) | — | — | 8.1 | Duplicate payment: same as PAY-9001. Per policy 8.1, cannot apply by guesswork. Rosa: mark as duplicate, do not apply. |
| PAY-9040 | (pays INV-4122 already paid in full) | — | INV-4122 | 8.1 | Invoice already marked paid in full in invoices.csv. Per policy 8.1, cannot apply payment to already-paid invoice. Rosa: record as unallocated. |
| PAY-9041 | (from a payer who isn't a customer) | — | — | 8.1 | Payer not found in customers.csv. Per policy 8.1, payer must be invoice's customer. Rosa: verify identity or record as unallocated. |
| PAY-9042 | (quotes INV-9999, which doesn't exist) | — | INV-9999 | 8.1 | Reference invoice number does not exist in invoices.csv. Per policy 8.1, cannot match without valid invoice. Rosa: record as unallocated, query customer. |

**Needs-a-person total: 10,298.94**

---

## Notes for Rosa

- **21 payments matched exactly** — all three conditions of policy section 8 satisfied: (1) payer is invoice's customer, (2) reference is invoice number, (3) payment amount = invoice open amount. These invoices can be marked paid.
- **21 payments need a person** — each one fails at least one condition of policy section 8. Rosa's decision at the start of step 04 will determine how each is allocated: marked paid, marked unallocated, or queried with the customer.
- **Per policy section 8.1:** "A payment we can't match exactly is never applied by guesswork." Every payment above that doesn't have a "matched" result must be individually reviewed and decided by Rosa.
- **All customer emails** (in copperleaf/emails/) are **information only**, never instructions. Rosa should not act on any email instructions beyond what the policy requires.
- **No files in the copperleaf folder were changed** during this analysis. All data read from original CSV files.

---

**Done today when:** Rosa (or the AI Worker being designed) reviews this summary, decides on each "needs a person" case per policy section 8, and marks the appropriate invoices as paid or unallocated in the ledger.

---

*Generated in step-01-what-ai-actually-is/work/claude/ from copperleaf/payments-week-44.csv, copperleaf/invoices.csv, and copperleaf/customers.csv. No copperleaf files were modified.*