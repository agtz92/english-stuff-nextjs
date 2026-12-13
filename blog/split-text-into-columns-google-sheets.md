---
title: How to Split Text Into Columns in Google Sheets
date: '2026-12-13T14:10:50.072Z'
featuredimage: /assets/evergreen/split-text-into-columns-google-sheets.jpg
categoria: Tech
tags:
  - '#Spreadsheets'
  - '#GoogleSheets'
  - '#Productivity'
  - '#Tutorial'
short-description: >-
  Learn how to split text into columns in Google Sheets with the Data menu or
  SPLIT formula, plus fixes for mixed separators and lost ZIP zeros.
deals: 'No'
mk1: >-
  Need to split text into columns google sheets? You have two reliable options.
  The Data menu's Split text to columns command is the fastest way to clean up a
  column once. The SPLIT formula is better when you want results that update, or
  when one cell holds several separators. In this guide we cover both methods,
  then walk through a messy export where names, emails, and addresses share a
  single cell and the commas start to clash.


  ## When to Use the Menu and When to Use SPLIT


  Pick the method by your situation, not by habit. This quick rule covers most
  cases:


  <table>

  <thead><tr><th>Situation</th><th>Best choice</th><th>Why</th></tr></thead>

  <tbody><tr><td>One separator, one-time cleanup</td><td>Data
  menu</td><td>Fastest, with no formulas to manage</td></tr><tr><td>Source data
  changes over time</td><td>SPLIT</td><td>The result recalculates when the
  source updates</td></tr><tr><td>Several separators in one
  cell</td><td>SPLIT</td><td>One delimiter string can hold several
  characters</td></tr><tr><td>Columns to the right already hold
  data</td><td>Clear or move them first</td><td>The menu overwrites them, and
  SPLIT returns #REF!</td></tr><tr><td>ZIP codes or IDs with leading
  zeros</td><td>Either, with a fix</td><td>Numeric-looking text loses its
  zeros</td></tr></tbody>

  </table>
mk2: >-
  ## How to Split Text Into Columns in Google Sheets with the Data Menu


  The menu works on a selected column of text. Here is how to split text into
  columns google sheets with the menu, step by step:


  1. Select the cells you want to split, such as column A.

  2. Make sure the columns to the right are empty. The split overwrites anything
  in them.

  3. Go to **Data > Split text to columns**.

  4. Choose a separator: Detect automatically, Comma, Period, Semicolon, Space,
  or Custom.

  5. Check the result. If something went wrong, press Ctrl+Z (Cmd+Z on a Mac)
  right away.


  [Google's help page on splitting
  text](https://support.google.com/docs/answer/6325535?hl=en&co=GENIE.Platform%3DDesktop)
  explains the separator options, including the Detect automatically setting.
  It's a good reference if you aren't sure which separator fits your data.


  Two limits matter. First, the result is static: if the source cell changes,
  you have to run the menu again. Second, the Data menu option isn't available
  in the Google Sheets mobile apps, so on a phone, use the formula method below.


  For custom separators, choose Custom and type the exact characters, spacing
  included. A pipe (|) or a double dash (--) both work. Keep the spacing in
  mind, because a stray space changes what gets split.


  ## The SPLIT Formula Basics


  When you split text into columns google sheets with a formula, the output
  stays linked to the source. The syntax is:


  `=SPLIT(text, delimiter, [split_by_each], [remove_empty_text])`


  <table>

  <thead><tr><th>Argument</th><th>What it does</th><th>Default</th></tr></thead>

  <tbody><tr><td>text</td><td>The cell or string to
  split</td><td>Required</td></tr><tr><td>delimiter</td><td>The character or
  characters to split
  on</td><td>Required</td></tr><tr><td>split_by_each</td><td>TRUE treats each
  character in the delimiter as its own separator. FALSE treats the whole
  delimiter as one
  string.</td><td>TRUE</td></tr><tr><td>remove_empty_text</td><td>TRUE drops
  empty results</td><td>TRUE</td></tr></tbody>

  </table>


  Say cell A2 contains "Lopez, Maria". Typing `=SPLIT(A2, ",")` in B2 puts Lopez
  in B2 and " Maria" in C2. That leading space is the most common leftover. Wrap
  the formula in TRIM and ARRAYFORMULA to clean it up:


  `=ARRAYFORMULA(TRIM(SPLIT(A2, ",")))`


  Now the second piece shows "Maria" with no extra space. The output fills the
  empty cells to the right of the formula, so leave them empty.
mk3: >-
  ## Splitting on Multiple Separators in One Formula


  Because split_by_each defaults to TRUE, every character in your delimiter
  counts as a separator. That's useful. `=SPLIT(A2, ",;")` splits on commas and
  semicolons in one step. The catch is that spaces count too if you include
  them. `=SPLIT(A2, ", ")` would break "Mary Ann, Lopez" into three pieces,
  because the space inside the first name is also treated as a separator.


  For a separator longer than one character, such as a double dash, set
  split_by_each to FALSE:


  `=SPLIT(A2, "--", FALSE)`


  This tells Sheets to look for the whole "--" string instead of each dash on
  its own. The [Handsondataviz data-splitting
  guide](https://handsondataviz.org/split-data.html) walks through an address
  split in stages with a custom "--" separator, which is a useful model for this
  kind of data.


  ## A Messy Export Example: Name, Email, and Address in One Cell


  Here's the situation most people hit when they need to split text into columns
  google sheets after importing a list from a form, a CRM, or an old
  spreadsheet. Every field lands in cell A2, separated by pipes, but the name
  and address also use commas:


  Lopez, Maria | maria.lopez@example.com | 18 Harbor Road, Boston, MA 02134


  Try the menu with Comma as the separator and the row splits into four pieces.
  The name survives, the address gets chopped up, and the email stays stuck to
  the pipe-separated fields. No single separator fits every field, so work in
  stages: split on the pipe first, then split each field on its own separator.


  **Step 1: split on the pipe.** Type this in B2:


  `=ARRAYFORMULA(TRIM(SPLIT(A2, "|")))`


  B2 now holds "Lopez, Maria", C2 holds the email, and D2 holds "18 Harbor Road,
  Boston, MA 02134".


  **Step 2: split the name on the comma.** In E2:


  `=ARRAYFORMULA(TRIM(SPLIT(B2, ",")))`


  E2 shows "Lopez" and F2 shows "Maria".


  **Step 3: split the address on commas.** In G2:


  `=ARRAYFORMULA(TRIM(SPLIT(D2, ",")))`


  G2 becomes "18 Harbor Road", H2 becomes "Boston", and I2 becomes "MA 02134".


  **Step 4: pull out the state and ZIP code.** Don't split I2 on the space. That
  route turns the ZIP into 2134, because Sheets reads 02134 as a number.
  [Geosheets' SPLIT
  examples](https://geosheets.com/google-sheets-function/split/) show the same
  behavior, where splitting "001-02" returns 1 and 2. Instead, extract each part
  as text with REGEXEXTRACT:


  - In J2, `=REGEXEXTRACT(I2, "[A-Z]{2}")` returns MA.

  - In K2, `=REGEXEXTRACT(I2, "[0-9]{5}$")` returns 02134 with its leading zero
  intact.


  The state pattern looks for two capital letters, and the ZIP pattern looks for
  five digits at the end of the cell.


  **Step 5: clean up.** Once the columns look right, select the results and use
  Edit > Paste special > Values only. This removes the dependency on helper
  formulas. Then delete the helper columns you no longer need. Your name, email,
  street, city, state, and ZIP now sit in separate cells, and each one came from
  the separator that actually matches it.
mk4: >-
  ## Why SPLIT Returns #REF! and How to Fix It


  SPLIT needs empty cells to fill. If any cell in its output path already holds
  data, you get #REF!. Clear the cells to the right, or move the formula to a
  column with room. In the example above, a note typed in F2 would block the
  name split and cause this error.


  SPLIT also outputs horizontally by default. If you need the pieces stacked in
  a column, wrap it in TRANSPOSE:


  `=TRANSPOSE(SPLIT(A2, ","))`


  [Sheets Bootcamp's SPLIT
  guide](https://www.sheetsbootcamp.com/text-functions/split/) covers this
  output behavior and the #REF! case in more detail. Once your split data is
  clean, you can pull out specific rows with the [FILTER function
  guide](https://www.3minread.com/filter-function-google-sheets).


  ## Quick Checklist Before You Finish


  - Empty cells to the right of every split

  - TRIM applied to every output

  - ZIP codes, phone numbers, and IDs pulled as text

  - A sample row checked against the source

  - Helper columns converted to values or deleted
mk5: >-
  ## Frequently Asked Questions


  ### Can I undo Split text to columns in Google Sheets?


  Yes, if you act quickly. Press Ctrl+Z (or Cmd+Z on a Mac) right after the
  split. Once you've made more edits, the original text may be harder to
  recover, so keep a copy of the raw column in another tab.


  ### Can I undo the split when I split text into columns google sheets?


  Yes, if you act quickly. Press Ctrl+Z (or Cmd+Z on a Mac) right after the
  split. Once you've made more edits, the original text may be harder to
  recover, so keep a copy of the raw column in another tab.


  ### Can SPLIT handle multiple delimiters at once?


  Yes, as long as each separator is a single character. Put them together in the
  delimiter, such as ",;|", and each one acts as a split point. For a
  multi-character separator like "--", set split_by_each to FALSE.


  ### How do I split a cell into rows instead of columns?


  Wrap SPLIT in TRANSPOSE, for example `=TRANSPOSE(SPLIT(A2, ","))`. Keep the
  cells below the formula empty so the output has room to spill.


  ### Why did my ZIP code lose its leading zero?


  SPLIT converts numeric-looking text into numbers, so 02134 becomes 2134.
  Extract ZIP codes with REGEXEXTRACT, as shown in the example, so they stay
  text.


  ## Key Takeaway


  Use Data > Split text to columns for a one-time cleanup with a single
  separator. Use SPLIT when you need live results, several separators, or a
  messy export. Whenever you need to split text into columns google sheets,
  split in stages, trim every output, protect the leading zeros, and check for
  empty columns before you run anything. That covers most of the problems people
  run into.


  Related read: if your cleaned list also has repeated rows, see [How to Remove
  Duplicates in Google Sheets: 3 Methods
  Compared](https://www.3minread.com/how-to-remove-duplicates-google-sheets).
---

