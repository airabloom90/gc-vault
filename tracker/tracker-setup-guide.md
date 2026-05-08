# GC Job Cost Tracker — Google Sheets Setup Guide

A contractor-grade job cost tracking system built for real South Florida residential work. Follow these steps once and you'll have a live, formula-driven tracker that takes 15 minutes a week to maintain.

---

## STEP 1: Import Each CSV as a Separate Tab

1. Open **Google Sheets** → Create a new blank spreadsheet
2. Name it: `MattBeth Job Cost Tracker — [YEAR]`
3. For each CSV file below, import it as a separate sheet tab:

**Import Process:**
- Go to **File → Import**
- Select **Upload** → drag in the CSV file
- Set Import Location: **"Insert new sheet(s)"**
- Separator: **Comma**
- Click **Import Data**

**After import, rename each tab:**
| CSV File | Tab Name |
|---|---|
| tracker-job-summary.csv | 📋 JOB SUMMARY |
| tracker-cost-breakdown.csv | 💰 COST BREAKDOWN |
| tracker-draw-schedule.csv | 🏦 DRAW SCHEDULE |
| tracker-change-orders.csv | 📝 CHANGE ORDERS |
| tracker-vendor-log.csv | 🔧 VENDOR LOG |

4. Delete the default `Sheet1` tab if empty.

---

## STEP 2: Set Up Key Formulas

After importing, add formulas to make the tracker live.

### On the JOB SUMMARY Tab

**Freeze the header row:** View → Freeze → 1 Row

**Add these columns (after your existing headers):**
- Column M: `Margin % (Budget)` — Formula: `=IF(D2>0, L2/D2, 0)` → Format as %
- Column N: `Margin % (Actual)` — Formula: `=IF(D2>0, M2/D2, 0)` → Format as %
- Column K: `Gross Profit (Budget)` — Formula: `=D2-I2`
- Column L: `Gross Profit (Actual)` — Formula: `=D2-J2`

**SUMIF to pull actual costs from Cost Breakdown tab:**

In Column J (Total Cost Actual), replace manual entry with:
```
=SUMIF('COST BREAKDOWN'!A:A, A2, 'COST BREAKDOWN'!K:K)
```
This auto-pulls totals from the breakdown whenever you update it.

**Days Remaining:**
Add a helper column `Days Remaining`:
```
=IF(G2<>"", "", MAX(0, F2 - TODAY()))
```
Format as Number. Shows 0 if past due date.

---

### On the COST BREAKDOWN Tab

**Variance $ (Column L):**
```
=J2 - K2
```
Positive = over budget. Negative = under budget.

**Variance % (Column M):**
```
=IF(J2>0, L2/J2, 0)
```
Format as %. Positive = over budget.

**Budgeted Total (Column J):**
```
=D2+F2+H2
```
(Labor + Materials + Sub)

**Actual Total (Column K):**
```
=E2+G2+I2
```

---

### On the DRAW SCHEDULE Tab

**Total Draws Received per Job:**
Use this in a summary row below each job's draws:
```
=SUMIF(A:A, "Rivera Addition", F:F)
```
Replace job name as needed.

**% of Contract Received:**
```
=SUMIF('DRAW SCHEDULE'!A:A, A2, 'DRAW SCHEDULE'!E:E) / D2
```
(Put this on the Job Summary tab — pulls draws received vs. contract amount)

---

## STEP 3: Color Coding (Conditional Formatting)

### On COST BREAKDOWN — Variance % Column (Column M)

Select the entire column M → **Format → Conditional Formatting**

Add 3 rules (in this order):

**Rule 1 — RED (10%+ over budget):**
- Format cells if: **Custom formula is**
- Formula: `=AND(M2<>"", M2>0.10)`
- Fill color: `#F4CCCC` (light red)
- Text color: `#CC0000` (dark red)

**Rule 2 — YELLOW (5–10% over budget):**
- Format cells if: **Custom formula is**
- Formula: `=AND(M2<>"", M2>=0.05, M2<=0.10)`
- Fill color: `#FFF2CC` (light yellow)
- Text color: `#7F6000` (dark yellow)

**Rule 3 — GREEN (on or under budget):**
- Format cells if: **Custom formula is**
- Formula: `=AND(M2<>"", M2<0.05)`
- Fill color: `#D9EAD3` (light green)
- Text color: `#274E13` (dark green)

### On JOB SUMMARY — Status Column

Select the Status column → **Format → Conditional Formatting**

- "Active" → Blue fill (`#CFE2F3`)
- "Completed" → Green fill (`#D9EAD3`)
- "Overrun" → Red fill (`#F4CCCC`)

---

## STEP 4: Linking Draw Schedule to Job Summary

1. On **JOB SUMMARY** tab, add two columns:
   - `Draws Billed` — pulls total of what's been invoiced
   - `Draws Received` — pulls total actually collected

2. In `Draws Received` column, use:
```
=SUMIF('DRAW SCHEDULE'!A:A, A2, 'DRAW SCHEDULE'!G:G)
```
(Column G = "Date Received" — but for dollar amounts, reference Column E "Draw Amount" filtered by whether Column G is filled)

**Better formula — only counts received draws:**
```
=SUMPRODUCT(('DRAW SCHEDULE'!A:A=A2)*('DRAW SCHEDULE'!G:G<>"")*('DRAW SCHEDULE'!E:E))
```

3. Add `Remaining to Bill`:
```
=D2 - [Draws Billed cell]
```

---

## STEP 5: Weekly 15-Minute Monday Morning Update

Run this every Monday before you start the week:

### ⏱️ 15-Minute Monday Ritual

**Minutes 1–3: Job Summary Tab**
- Update `Status` for any job that changed (Active / Completed / Overrun)
- Update `End Date (Actual)` for any job completed last week
- Scan `Margin % (Actual)` — flag anything under 20%

**Minutes 4–8: Cost Breakdown Tab**
- For each active job: enter last week's actual labor and materials costs
- Check Variance % column — red items get a note in the Notes column
- Any line showing 10%+ over budget → log in Notes and add to your weekly meeting agenda

**Minutes 9–11: Draw Schedule Tab**
- Mark any draw received last week (enter Date Received + Invoice #)
- Check if any upcoming draws are ready to request (milestone reached?)
- Draft the invoice for any completed milestone

**Minutes 12–14: Change Orders Tab**
- Update status on any pending COs
- Follow up on any CO older than 7 days with no client response
- Log approval dates immediately when received

**Minute 15: Vendor Log**
- Update Last Used Date for any vendor used last week
- Update ratings if experience changed
- Flag any expiring licenses or insurance (within 60 days)

---

## STEP 6: Monthly Profit Review (First Monday of Month)

Use the JOB SUMMARY tab as your primary view:

**10 Questions to Answer:**
1. What's my **total active contract value** this month? (`=SUM` of Contract Amount for Active jobs)
2. What's my **actual margin %** across completed jobs vs. budgeted?
3. Which jobs are **overrunning**? What's the cause?
4. Are all **change orders captured** in revenue? (COs should add to Contract Amount)
5. What **draws are outstanding**? (Billed but not received)
6. What's my **cash in vs. cash out** ratio this month?
7. Any vendors with **expired insurance**? (Check Vendor Log)
8. What's my **pipeline** (contract amount of not-yet-started jobs)?
9. What's my **backlog** in months of work?
10. Am I on track for my **annual revenue target**?

**Format your review:**
- Print or screenshot the Job Summary tab
- Circle any red/yellow lines
- Write 3 action items on a sticky note
- Done in 20 minutes

---

## TIPS FOR POWER USERS

- **Never delete rows** — mark Status as "Archived" instead
- **Lock header rows** — View → Freeze → 1 row on every tab
- **Share with your superintendent** — give Edit access to Cost Breakdown only (use Protected Ranges for the other tabs)
- **Duplicate the spreadsheet** for each new year — don't reuse
- **Add a NOTES tab** for job-level meeting notes, links to permits, and inspection records
- **Use Google Drive comments** on any cell where a number needs explanation
