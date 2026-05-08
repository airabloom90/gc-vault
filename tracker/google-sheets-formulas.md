# Google Sheets Formula Reference — GC Job Cost Tracker

All formulas below are copy-paste ready. Replace row numbers (`2`) with your actual row. Column letters match the standard tracker import layout.

---

## 1. MARGIN % FORMULA

**Budgeted Gross Margin %:**
```
=IF(D2>0, (D2-I2)/D2, 0)
```
- `D2` = Contract Amount
- `I2` = Total Cost (Budget)
- Format cell as **Percentage** (0.00%)

**Actual Gross Margin %:**
```
=IF(D2>0, (D2-J2)/D2, 0)
```
- `J2` = Total Cost (Actual)

**Plain English:** (Revenue - Cost) ÷ Revenue = Margin %

---

## 2. VARIANCE CALCULATIONS

**Variance Dollar Amount (how much over/under budget):**
```
=K2 - J2
```
- `J2` = Budgeted Total
- `K2` = Actual Total
- **Positive = over budget (bad). Negative = under budget (good).**

**Variance % (how much over/under as percentage):**
```
=IF(J2>0, (K2-J2)/J2, 0)
```
- Format as Percentage
- Positive % = over budget

**Absolute variance (always positive — for sorting):**
```
=ABS(K2-J2)
```

---

## 3. CONDITIONAL FORMATTING — GREEN / YELLOW / RED

Apply to the Variance % column (or Margin % column). These are **exact formulas** for the conditional formatting rule dialog.

### Cost Breakdown Tab — Variance % Column (Column M)

Select range `M2:M1000` → Format → Conditional Formatting → Add 3 rules:

**🔴 RED — Over Budget by 10%+:**
```
=AND(M2<>"", M2>0.10)
```
Fill: `#F4CCCC` | Text: `#CC0000`

**🟡 YELLOW — Over Budget 5-10%:**
```
=AND(M2<>"", M2>=0.05, M2<=0.10)
```
Fill: `#FFF2CC` | Text: `#7F6000`

**🟢 GREEN — On or Under Budget (< 5% over):**
```
=AND(M2<>"", M2<0.05)
```
Fill: `#D9EAD3` | Text: `#274E13`

> **Note:** Rules are evaluated top-down. Set them in this order so RED overrides YELLOW.

### Job Summary Tab — Margin % Column

Apply to Margin % (Actual) column:

**🔴 RED — Margin below 15% (danger zone):**
```
=AND(N2<>"", N2<0.15)
```

**🟡 YELLOW — Margin 15-20% (watch closely):**
```
=AND(N2<>"", N2>=0.15, N2<0.20)
```

**🟢 GREEN — Margin 20%+ (healthy):**
```
=AND(N2<>"", N2>=0.20)
```

---

## 4. SUMIF — PULL JOB TOTALS FROM COST BREAKDOWN

**Pull Actual Total Cost for a specific job:**
```
=SUMIF('COST BREAKDOWN'!A:A, A2, 'COST BREAKDOWN'!K:K)
```
- Use this in the **Job Summary** tab, Column J (Total Cost Actual)
- `A2` = Job Name on Job Summary tab
- Column A on COST BREAKDOWN = Job Name
- Column K on COST BREAKDOWN = Actual Total

**Pull Budgeted Total Cost for a specific job:**
```
=SUMIF('COST BREAKDOWN'!A:A, A2, 'COST BREAKDOWN'!J:J)
```

**Pull totals for a specific job + category:**
```
=SUMIFS('COST BREAKDOWN'!K:K, 'COST BREAKDOWN'!A:A, A2, 'COST BREAKDOWN'!B:B, "Framing")
```
- Pulls actual cost for just the Framing category on job in A2

**Pull labor only across all jobs:**
```
=SUMIF('COST BREAKDOWN'!A:A, A2, 'COST BREAKDOWN'!E:E)
```
- Column E = Actual Labor $

---

## 5. RUNNING TOTAL — DRAWS RECEIVED vs. CONTRACT

**Total Draws Received for a job (by job name):**
```
=SUMIF('DRAW SCHEDULE'!A:A, A2, 'DRAW SCHEDULE'!E:E)
```
- Only works if ALL draws are marked received. Use the next formula for partial.

**Total Draws Actually Received (only rows with a received date):**
```
=SUMPRODUCT(('DRAW SCHEDULE'!A:A=A2)*('DRAW SCHEDULE'!G:G<>"")*('DRAW SCHEDULE'!E:E))
```
- `A2` = Job Name
- Column G = Date Received (blank if not yet collected)
- Column E = Draw Amount

**Remaining Contract Balance:**
```
=D2 - SUMPRODUCT(('DRAW SCHEDULE'!A:A=A2)*('DRAW SCHEDULE'!G:G<>"")*('DRAW SCHEDULE'!E:E))
```
- `D2` = Contract Amount
- Result = how much you still need to collect

**% of Contract Collected:**
```
=SUMPRODUCT(('DRAW SCHEDULE'!A:A=A2)*('DRAW SCHEDULE'!G:G<>"")*('DRAW SCHEDULE'!E:E)) / D2
```
Format as Percentage.

---

## 6. DAYS REMAINING CALCULATION

**Days until estimated completion:**
```
=IF(G2<>"", "Complete", MAX(0, F2 - TODAY()))
```
- `G2` = End Date (Actual) — if filled, job is done
- `F2` = End Date (Estimated)
- Returns 0 if past due (not negative)
- Format as **Number**

**Days since job started:**
```
=TODAY() - E2
```
- `E2` = Start Date

**Days job was over schedule (completed jobs):**
```
=IF(AND(G2<>"", G2>F2), G2-F2, 0)
```
- Returns days overrun if actual end > estimated end
- Returns 0 if on time or not yet complete

**Flag jobs within 14 days of deadline (conditional formatting):**
Apply to the Days Remaining column:
```
=AND(F2<>"", G2="", F2-TODAY()<=14, F2-TODAY()>=0)
```
Fill: `#FCE5CD` (orange warning) | Text: `#783F04`

---

## BONUS: USEFUL UTILITY FORMULAS

**Count active jobs:**
```
=COUNTIF('JOB SUMMARY'!H:H, "Active")
```

**Sum all active contract value:**
```
=SUMIF('JOB SUMMARY'!H:H, "Active", 'JOB SUMMARY'!D:D)
```

**Average actual margin on completed jobs:**
```
=AVERAGEIF('JOB SUMMARY'!H:H, "Completed", 'JOB SUMMARY'!N:N)
```

**Count pending change orders:**
```
=COUNTIF('CHANGE ORDERS'!J:J, "Pending")
```

**Total $ in pending change orders:**
```
=SUMIF('CHANGE ORDERS'!J:J, "Pending", 'CHANGE ORDERS'!H:H)
```

**Vendors with expired insurance (count):**
```
=COUNTIF('VENDOR LOG'!G:G, "<" & TODAY())
```

**Vendors expiring within 60 days:**
```
=COUNTIFS('VENDOR LOG'!G:G, ">=" & TODAY(), 'VENDOR LOG'!G:G, "<=" & (TODAY()+60))
```

---

## FORMAT REMINDERS

| Column Type | Format |
|---|---|
| Dollar amounts | `$#,##0.00` |
| Percentages | `0.00%` |
| Dates | `MM/DD/YYYY` |
| Days (numbers) | `0` (no decimals) |
| Job names | Plain text — no symbols |

**To apply number format:** Select cells → Format → Number → Custom number format → paste the format string above.
