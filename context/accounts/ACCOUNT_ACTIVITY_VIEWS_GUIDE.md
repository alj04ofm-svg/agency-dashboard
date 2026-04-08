# ACCOUNT ACTIVITY CHECKLIST — View Setup Guide
*For: Cam / ALJ | Updated: 2026-03-31*

---

## WHAT TO SET UP — 5 Views

Click the **+** button next to the tab name to add each view.

---

### VIEW 1 — "📋 Daily Work" *(default view)*
**Use:** Day-to-day checking. See what's due today across all accounts.

| Setting | Value |
|---|---|
| **Group 1** | MODEL → A → Z |
| **Group 2** | ACCOUNTS → A → Z |
| **Filter 1** | Session Date \| is \| Today |

**Field order (drag to reorder):**
1. ACCOUNTS
2. MODEL
3. WEEK DAY
4. REEL 1 POSTED
5. REEL 1 LINK
6. REEL 2 POSTED
7. REEL 2 LINK
8. 1 STORY / 2-3 Stories Posted
9. PROOF STATUS *(new — shows ✅/⚠️)*
10. Assignee
11. Daily Done
12. TASKS LAST MODIFIED

---

### VIEW 2 — "📅 This Week"
**Use:** Weekly overview. See all accounts for the current week.

| Setting | Value |
|---|---|
| **Group 1** | MODEL → A → Z |
| **Group 2** | ACCOUNTS → A → Z |
| **Filter 1** | YEAR WEEK NO. \| contains \| Week 14 *(or current week)* |

**Field order:** Same as View 1, plus:
- YEAR WEEK NO.
- Session Date

---

### VIEW 3 — "🔍 Proof Check"
**Use:** Cam's accountability view. Find every reel that's been ticked without a link.

| Setting | Value |
|---|---|
| **Group 1** | MODEL → A → Z |
| **Group 2** | ACCOUNTS → A → Z |
| **Filter 1** | PROOF STATUS \| is \| Issue ⚠️ |
| **Sort** | Session Date → Oldest first |

**Field order:**
1. ACCOUNTS
2. MODEL
3. Session Date
4. WEEK DAY
5. REEL 1 POSTED
6. REEL 1 LINK *(red background if empty — makes missing links obvious)*
7. REEL 2 POSTED
8. REEL 2 LINK
9. PROOF STATUS
10. Assignee

*Tip: right-click a cell → Conditional formatting → if REEL 1 LINK is empty + REEL 1 POSTED = true → make cell red*

---

### VIEW 4 — "✅ Verified"
**Use:** See what's confirmed done. Clean view of good records.

| Setting | Value |
|---|---|
| **Group 1** | MODEL → A → Z |
| **Group 2** | ACCOUNTS → A → Z |
| **Filter 1** | PROOF STATUS \| is \| Verified ✅ |

---

### VIEW 5 — "👤 My Tasks"
**Use:** VA sees only their own accounts.

| Setting | Value |
|---|---|
| **Group 1** | ACCOUNTS → A → Z |
| **Filter 1** | Assignee \| has any of \| [Your name] |
| **Filter 2** | Session Date \| is \| Today |

---

## HOW TO SET UP EACH VIEW — Step by Step

### Step 1 — Open the table
https://airtable.com/appi9PUu4ZqKiOXkw/tblKUX8zTJ0EXZYlz

### Step 2 — Add a new view
1. Look to the left of the screen — you'll see existing view names (e.g. "Grid view")
2. Click the **+** (add view) button
3. Name it e.g. "📋 Daily Work"
4. Choose type: **Grid**
5. Click Create

### Step 3 — Set the grouping
1. Click **Grouping** in the toolbar
2. Click **Add group**
3. Select: **MODEL** → Order: **A → Z**
4. Click **Add group** again
5. Select: **ACCOUNTS** → Order: **A → Z**
6. Click Apply

### Step 4 — Set the filter
1. Click **Filter** in the toolbar
2. Click **Add condition**
3. Field: **Session Date**
4. Condition: **is**
5. Value: **Today**
6. Click Apply

### Step 5 — Reorder fields
1. Click the **...** icon on any column header
2. Or look for a field order button / drag handles
3. Drag to match the recommended field order above

*(If you can't reorder via the UI — field order in grid view defaults to how fields were created. It's not critical for function.)*

### Step 6 — Repeat for each view
Create the next view starting from Step 2. Each view remembers its own grouping and filters.

---

## FIELD QUICK REFERENCE

| Field | Type | Use for |
|---|---|---|
| MODEL | singleSelect | Group by model (AMAM, ELLA, REN, TYLER) |
| ACCOUNTS | singleSelect | Which IG account |
| Session Date | date | The working day |
| YEAR WEEK NO. | formula | Auto-calculates "2026 - Week 14" |
| WEEK DAY | text | MON, TUE, WED etc. |
| REEL 1 POSTED | checkbox | VA ticks when posted |
| REEL 1 LINK | url | VA pastes reel link here |
| REEL 2 POSTED | checkbox | VA ticks when posted |
| REEL 2 LINK | url | VA pastes reel link here |
| PROOF STATUS | singleSelect | Auto-set by proof_checker.py: Pending / Verified ✅ / Issue ⚠️ |
| Assignee | collaborator | VA name |

---

## PROOF STATUS — HOW IT WORKS

`PROOF STATUS` is auto-populated by running:
```bash
python3 shift_tracker/proof_checker.py --sync
```

- **Pending** = reel not yet posted
- **Issue ⚠️** = reel ticked but no link, OR link is dead
- **Verified ✅** = reel ticked AND link is live

Run `--sync` regularly to keep it up to date. Can be scheduled daily via cron.

---

*Questions? Message Cam/ALJ*
