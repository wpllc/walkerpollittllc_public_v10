---
title: "Your Road Receipts Need a Filing System, Not a Glove Box"
slug: road-receipt-data-hygiene
description: "Build a reliable travel expense register with stable receipt identifiers, explicit data types and simple reconciliation checks."
date: 2026-12-19
tags: [Field engineering, Travel expenses, Power Query, Road life, Per diem]
---

# Your Road Receipts Need a Filing System, Not a Glove Box

*Traveling Professional Series — Walker Pollitt LLC*

## Capture the transaction before it disappears

A technician working rotating shifts may collect fuel receipts, hotel folios, parking charges and grocery receipts from several towns. At the end of the assignment, a pile of photographs is not a usable ledger. Record each transaction when practical and retain the original receipt in approved storage.

## Use one row per financial event

Keep ReceiptID and AssignmentID as text; TransactionDate as a date; Amount as a fixed decimal; Currency and Category as text; and EvidencePath as a reference to the original. Keep a separate status for missing evidence. Do not use full card numbers, customer details or restricted jobsite information in a personal register.

## Do not let the spreadsheet reinterpret your receipts

Power Query automatically detects column types in many imported files. A receipt ID such as 00042 can lose leading zeros if converted to a number. Dates such as 03/04/2026 can be ambiguous. Set identifiers to text before automatic conversion, specify the source locale for date conversions, and preserve the original value when resolving ambiguity. Use the fixed decimal type for dollar amounts; it does not automatically convert currencies.

## Reconcile charges and refunds

Consider a hypothetical lodging charge of $240, a subsequent refund of $60, and a separate fuel charge of $42.50. The net recorded cost is $222.50. Keep the refund as a separate negative transaction linked to the original charge rather than changing the original receipt. A receipt and its matching card statement entry are evidence for the same transaction, not two expenses.

## Build a weekly closeout habit

Compare the register with authorized card or reimbursement records, flag duplicates and missing receipts, and record the reason for any correction. A pending card authorization is not a final charge. Keep reimbursement eligibility and tax treatment separate from the spending calculation; the written travel policy governs what can be claimed.

## Make the system portable

For remote projects in the northern Plains, mountain communities or anywhere connectivity is unreliable, use an approved offline capture method and reconcile after reconnecting. Separate personal and employer records and follow retention requirements. You should be able to reconstruct the cost of an assignment without depending on memory or an overflowing glove box.

**Continue learning:** [Microsoft Learn — Data types in Power Query](https://learn.microsoft.com/en-us/power-query/data-types?wt.mc_id=studentamb_521824)

*Prepared with OpenAI ChatGPT assistance.*
