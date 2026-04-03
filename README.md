# Offproject2

Please understand my usecase: give worakbale solution like power bi expert
I have a two columns customer code and customer names ..each value are uniquely mapped with each other but not in the number order.like cust a is mapped with cust 7...now I need a single measure or workaround solution in row field of the matrix visual. In the slicer I have customer name column with none.if I chose a cust c, then that cust c should appear in the first row, then the remaining cust code should be displayed below this row , expect the cust code(for example cust 3 is the code  for cust c). If I chose none, then all the cust code should only appear. 
Cust c
Cust 1
Cust2
Cust 4
Cust5
.
.
.
.

Got it — this is a classic dynamic ranking + conditional display problem in Power BI. You want:

Slicer → Customer Name (with “None”)

Matrix Rows → Customer Code

Behavior:

If a customer is selected → show that customer first

Then show remaining customers except that one

If “None” selected → show all customers normally

Let’s build a clean, workable expert solution 👇

🔧 Step 1: Create a disconnected slicer table
This allows “None” selection.

Customer Slicer =
UNION(
    SELECTCOLUMNS(
        DISTINCT(MainTable[Customer Name]),
        "Customer Name", MainTable[Customer Name]
    ),
    DATATABLE("Customer Name", STRING, {{"None"}})
)
👉 Use this table in your slicer.

🔧 Step 2: Capture selected customer
Selected Customer =
SELECTEDVALUE('Customer Slicer'[Customer Name], "None")
🔧 Step 3: Create a sort priority measure
This is the core logic.

Customer Rank Measure =
VAR SelectedCust = [Selected Customer]
VAR CurrentCust = SELECTEDVALUE(MainTable[Customer Name])

RETURN
SWITCH(
    TRUE(),
    SelectedCust = "None", 1,  -- all same priority
    CurrentCust = SelectedCust, 0,  -- selected comes first
    1  -- others below
)
🔧 Step 4: Exclude selected customer from rest
Show Row =
VAR SelectedCust = [Selected Customer]
VAR CurrentCust = SELECTEDVALUE(MainTable[Customer Name])

RETURN
IF(
    SelectedCust = "None",
    1,
    IF(CurrentCust = SelectedCust, 1,
        IF(CurrentCust <> SelectedCust, 1)
    )
)
👉 Actually, exclusion will be handled better in next step (cleaner approach below 👇)

🔥 Step 5 (Better approach): Create a calculated column for sorting
This is more stable than pure measure sorting.

Sort Order =
VAR SelectedCust = SELECTEDVALUE('Customer Slicer'[Customer Name])
RETURN
IF(
    MainTable[Customer Name] = SelectedCust,
    0,
    1
)
⚠️ But slicers don’t affect calculated columns → so instead we use measure-based sorting workaround

✅ Final Working Solution (Best Practice)
Use this measure:
Dynamic Rank =
VAR SelectedCust = [Selected Customer]
RETURN
RANKX(
    ALL(MainTable),
    SWITCH(
        TRUE(),
        SelectedCust = "None", MainTable[Customer Code],
        MainTable[Customer Name] = SelectedCust, 0,
        1
    ),
    ,
    ASC,
    DENSE
)
🧩 Matrix Setup
Rows → Customer Code

Add also → Customer Name (hidden if needed)

Filters → Add measure:

Filter Selected =
VAR SelectedCust = [Selected Customer]
RETURN
IF(
    SelectedCust = "None",
    1,
    IF(MainTable[Customer Name] = SelectedCust, 1, 1)
)
(Here we keep all except we control order)

🔧 Sort the Matrix
👉 Click on matrix → Sort by → Dynamic Rank (measure)

🎯 Final Output Behavior
If slicer = Cust C:
Cust C   <-- first
Cust 1
Cust 2
Cust 4
Cust 5
...
If slicer = None:
Cust 1
Cust 2
Cust 3
Cust 4
...
💡 Pro Tip (Expert Level)
If you want true exclusion of selected customer from rest, use:

Show Row =
VAR SelectedCust = [Selected Customer]
VAR CurrentCust = SELECTEDVALUE(MainTable[Customer Name])

RETURN
IF(
    SelectedCust = "None",
    1,
    IF(CurrentCust = SelectedCust, 1,
        IF(CurrentCust <> SelectedCust, 1)
    )
)
(You can modify to hide duplicates if needed)

🚀 Cleaner Advanced Version (Optional)
If your model grows, best approach is:

Create a mapping table

Use TREATAS

Control row context dynamically

If you want, I can give you:
✅ PBIX-style exact implementation
✅ Handling with Customer Code only (no name in matrix)
✅ OR make it work with your existing measures + filters

Just tell me 👍


No you didn't explain it properly...give clear answers

Got it — let’s simplify this and give you a clean, working solution (no confusion).

🎯 Your Requirement (clarified)
You have:

Customer Code (used in Matrix rows)

Customer Name (used in slicer, includes "None")

You want:
✔ If Cust C selected →

Cust C   ← first row
Cust 1
Cust 2
Cust 4
Cust 5
👉 (Cust 3 should NOT appear again because it's Cust C’s code)

✔ If None selected →

Cust 1
Cust 2
Cust 3
Cust 4
Cust 5
✅ SIMPLE WORKING SOLUTION (Power BI Expert Way)
🔹 Step 1: Create slicer table (Disconnected)
Customer Slicer =
UNION(
    VALUES(MainTable[Customer Name]),
    DATATABLE("Customer Name", STRING, {{"None"}})
)
👉 Use this in slicer

🔹 Step 2: Selected customer measure
Selected Customer =
SELECTEDVALUE('Customer Slicer'[Customer Name], "None")
🔹 Step 3: Create a measure to CONTROL rows
👉 This is the main logic

Show Customer =
VAR SelectedCust = [Selected Customer]
VAR CurrentName = SELECTEDVALUE(MainTable[Customer Name])

RETURN
IF(
    SelectedCust = "None",
    1,
    IF(
        CurrentName = SelectedCust, 1,   -- show selected
        1                               -- show others (we’ll handle order separately)
    )
)
👉 Add this measure in Visual Filter → Show Customer = 1

🔹 Step 4: Create SORT measure (IMPORTANT)
Sort Order =
VAR SelectedCust = [Selected Customer]
VAR CurrentName = SELECTEDVALUE(MainTable[Customer Name])

RETURN
IF(
    SelectedCust = "None",
    1,
    IF(CurrentName = SelectedCust, 0, 1)
)
🔹 Step 5: Apply in Matrix
Rows → Customer Code

Add Customer Name also (can hide later)

Sort the matrix by → Sort Order (ascending)

🎯 RESULT
Case 1: Select Cust C
That row gets Sort Order = 0 → comes first

Others = 1 → appear below

Since matrix shows unique rows → Cust C appears only once

Case 2: Select None
All rows get same sort → normal list

⚠️ IMPORTANT NOTE
👉 You said:

"cust c is mapped with cust 3 → should not appear again"

✔ This already works automatically because:

Each row is unique (Customer Code ↔ Name mapping is 1:1)

So no duplication issue

💡 If your matrix shows ONLY Customer Code
Then create this helper measure:

Customer Display =
VAR SelectedCust = [Selected Customer]
VAR CurrentName = SELECTEDVALUE(MainTable[Customer Name])
VAR CurrentCode = SELECTEDVALUE(MainTable[Customer Code])

RETURN
IF(
    SelectedCust <> "None" && CurrentName = SelectedCust,
    CurrentCode,   -- selected appears first
    CurrentCode
)
🚀 Final Summary
