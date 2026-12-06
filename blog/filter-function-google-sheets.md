---
title: 'FILTER Function in Google Sheets: A Practical Guide'
date: '2026-12-06T14:08:26.796Z'
featuredimage: /assets/evergreen/filter-function-google-sheets.jpg
categoria: Tech
tags:
  - '#Spreadsheets'
  - '#Formulas'
  - '#GoogleSheets'
  - '#Productivity'
short-description: >-
  Learn the FILTER function in Google Sheets through three real examples:
  status, AND/OR conditions, chosen columns, and fixing range errors.
deals: 'No'
mk1: >-
  The filter function [Google Sheets](https://continuu.it) provides returns only
  the rows that match the conditions you set, and it writes them into a new
  block without changing your original data. The basic pattern is
  `=FILTER(range, condition)`, and it returns #N/A when nothing matches. Below
  are three working examples (filtering by status, combining AND and OR
  conditions, and returning only the columns you need) plus a fix for the range
  errors that break most filter function Google Sheets formulas.


  ## How the filter function Google Sheets works


  The syntax is:


  `=FILTER(range, condition1, [condition2, ...])`


  - **range** is the data you want back, such as A2:E100.

  - **condition1** is a test that returns TRUE or FALSE for each row, such as
  C2:C100="Paused".

  - **Additional conditions** are optional. Each one is applied to the same set
  of rows.


  Every condition range must cover exactly the same rows as the source range. If
  your data is in A2:E100, your condition must be C2:C100, not C2:C120. The
  [FILTER reference from Google Docs Editors
  Help](https://support.google.com/docs/answer/3093197?hl=en) covers the basic
  behavior and is worth bookmarking.


  ### Set up a sample sheet


  Imagine a tab called Projects with five columns: Project (A), Owner (B),
  Status (C), Budget (D), and Due date (E). Row 1 holds the headers, and the
  data runs from row 2 to row 100. Put your formulas in column G or further
  right so they don't collide with the data. FILTER returns values only, so it
  won't copy the header row. If you want headers in the output, type them above
  the formula yourself. This sample sheet is the setup for every filter function
  Google Sheets example below.
mk2: >-
  ## Example 1: Filter rows by status


  To show only the paused projects, use:


  `=FILTER(A2:E100, C2:C100="Paused")`


  Google Sheets returns every row where column C says Paused, with all five
  columns intact. Two things trip people up:


  - **Extra spaces break matches.** A cell reading “Paused ” with a trailing
  space won't equal “Paused”. Use a dropdown list in the Status column so every
  entry is spelled the same way. Our guide on [how to create a dropdown list in
  Google
  Sheets](https://www.3minread.com/how-to-create-dropdown-list-google-sheets)
  shows the steps.

  - **Blank rows can sneak in.** If your range runs past your last project,
  exclude empty rows with a second condition, as shown in the FAQ below.


  A status column does this job by hand, and the same logic applies to a
  personal project list. Whether you track projects in a spreadsheet or a
  dedicated tool, the goal is the same: make sure stalled work is easy to spot.


  ## Example 2: Combine conditions with AND and OR


  ### AND: every condition must be true


  Commas work as AND. This formula returns active projects with a budget above
  5,000:


  `=FILTER(A2:E100, C2:C100="Active", D2:D100>5000)`


  Each extra condition narrows the results. Change the threshold in the formula,
  and the output updates right away.


  ### OR: any condition can be true


  Commas can't express OR, because each comma adds another test that must pass.
  Instead, wrap each test in parentheses and join them with a plus sign:


  `=FILTER(A2:E100, (C2:C100="Paused")+(C2:C100="Killed"))`


  This returns rows that are either paused or killed. The parentheses are
  required. Without them, the comparison runs after the addition, and you get an
  error or the wrong rows.


  You can mix the two. This returns Active projects owned by Ana or Luis:


  `=FILTER(A2:E100, C2:C100="Active", (B2:B100="Ana")+(B2:B100="Luis"))`
mk3: >-
  ## Example 3: Return only the columns you need


  FILTER returns whole rows from the range you give it. To keep only some
  columns, pair it with CHOOSECOLS. This formula returns Project, Status, and
  Due date for paused projects:


  `=FILTER(CHOOSECOLS(A2:E100, 1, 3, 5), C2:C100="Paused")`


  CHOOSECOLS counts columns inside the range you give it: 1 is column A, 3 is
  column C, and 5 is column E. Reorder the numbers to rearrange the output, for
  example 5, 1, 3 to put the due date first. The condition range, C2:C100, still
  has 99 rows, matching the source. That's the rule to remember: whatever you
  extract, the condition ranges must line up row for row with the source.


  ## How to fix the range error


  Most FILTER failures come down to three messages. This table shows what each
  one means and the fastest fix.


  <table>

  <thead><tr><th>Message</th><th>What it means</th><th>Fix</th></tr></thead>

  <tbody><tr><td>#N/A: No matches in the range</td><td>No rows meet your
  conditions</td><td>Usually expected; wrap the formula in
  IFNA</td></tr><tr><td>#VALUE!: Array arguments to FILTER are of different
  size</td><td>The source range and a condition range have different row
  counts</td><td>Make every range start and end on the same
  rows</td></tr><tr><td>#REF!: Array result was not expanded because it would
  overwrite data</td><td>Cells below or to the right of the formula already
  contain values</td><td>Clear the blocked cells or move the
  formula</td></tr></tbody>

  </table>


  ### Don't hide the size error


  Many guides recommend wrapping FILTER in IFERROR. That also hides mismatched
  ranges, so a broken formula looks like an empty result. Use IFNA instead,
  which only catches the no-match case. [SheetError's no-match
  guide](https://sheeterror.com/tutorials/filter-no-match/) covers the same
  situation.


  `=IFNA(FILTER(A2:E100, C2:C100="Closed"), "No matches")`


  Now a height mismatch still shows #VALUE!, so you catch it immediately.


  ### Clear the space for the spill


  When you see the #REF! spill error, check the cells below and to the right of
  your formula. Any value there, including a stray space, blocks the output.
  Select the area, delete the contents, and the results will fill in.


  ### Find mismatched ranges fast


  Click each range in the formula and check its row numbers. A common culprit is
  one range ending at row 100 and another at row 120. Use the same end row in
  every range, and if your data grows, extend them all together.
mk4: >-
  ## Google Sheets vs. Excel: the third argument


  If you're moving from Excel, watch the argument order. In Excel, the third
  argument of FILTER is if_empty, the text shown when nothing matches. In Google
  Sheets, every argument after the range is another condition, so there is no
  built-in empty message. To show a custom message in Sheets, use IFNA as shown
  above. [XelPlus's FILTER
  guide](https://www.xelplus.com/google-sheets-filter-function/) explains the
  difference in more detail.


  ## FILTER or the built-in filter?


  Data > Create a filter hides rows in place, which is handy for a quick look at
  one sheet. FILTER does something different: it writes a separate block of
  results that updates when the source changes, and you can use that block in
  other formulas or charts. Use the built-in filter for one-off viewing and
  FILTER when the result needs to stay current or feed another part of the
  workbook. For the built-in tool, see [Google's guide to sorting and filtering
  data](https://support.google.com/docs/answer/3540681?hl=en-na).
mk5: >-
  ## FAQ


  ### Why does FILTER return #N/A?


  It means no rows matched your conditions. Check that your criteria match the
  cell text exactly, including trailing spaces. If the empty result is expected,
  wrap the formula in IFNA to show a message. If you see #VALUE! instead, you
  have a size mismatch.


  ### How do I filter rows that contain a word?


  An exact comparison needs a full match, so use SEARCH inside ISNUMBER for
  partial matches:


  `=FILTER(A2:E100, ISNUMBER(SEARCH("budget", A2:A100)))`


  This returns any row whose project name includes “budget”, regardless of
  capitalization.


  ### How do I filter out blank rows?


  Add a condition that the key column isn't empty:


  `=FILTER(A2:E100, A2:A100<>"")`


  ### Does FILTER work the same way in Excel?


  Not exactly. Both programs have the function, but Excel's third argument is
  if_empty, while the filter function Google Sheets uses treats every argument
  after the range as a condition. A formula with extra conditions can behave
  differently when moved to Excel, so review the argument order before you reuse
  it.


  ## Conclusion


  FILTER is most useful when you know what you want back: filter by a status
  column, combine AND and OR tests with the right syntax, and pair it with
  CHOOSECOLS when you need fewer columns. Keep every range on the same rows, use
  IFNA instead of IFERROR, and clear anything blocking the spill. Mastering the
  filter function Google Sheets offers will save you hours of manual sorting.
  For more ways to count matching rows, read our guide to [COUNTIFS in Google
  Sheets with two
  conditions](https://www.3minread.com/countifs-google-sheets-two-conditions).
---

