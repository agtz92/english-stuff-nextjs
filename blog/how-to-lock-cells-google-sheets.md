---
title: 'How to Lock Cells in Google Sheets, Step by Step'
date: '2026-12-14T20:30:14.412Z'
featuredimage: /assets/evergreen/how-to-lock-cells-google-sheets.jpg
categoria: Tech
tags:
  - '#Spreadsheets'
  - '#GoogleSheets'
  - '#Productivity'
  - '#Tutorial'
short-description: >-
  Learn how to lock cells in Google Sheets using Protect sheets and ranges, lock
  a sheet except input cells, and test that teammates are blocked.
deals: 'No'
mk1: >-
  Want to know how to lock cells in Google Sheets? Select the cells, open Data >
  Protect sheets and ranges, choose who can edit, and click Done. The steps are
  quick, and they keep teammates from accidentally overwriting formulas,
  headers, or totals. One thing to know first: Google doesn't use the word
  'lock' in its menus. The feature is called protected ranges, and the menu item
  is Protect sheets and ranges.


  ## How to Lock Cells in Google Sheets, Step by Step


  ### Method 1: Use the Data menu


  1. Select the cell or range you want to protect.

  2. Click Data in the top menu, then choose Protect sheets and ranges.

  3. The sidebar opens with your selection in the Range field. Add a short
  description, such as 'Totals, do not edit'.

  4. Under Set permissions, pick one of two options: Show a warning when editing
  this range, or Restrict who can edit this range.

  5. If you chose restriction, select Only you or Custom. With Custom, add the
  email addresses of teammates who should be able to edit.

  6. Click Done.


  ### Method 2: Use the right-click menu


  1. Right-click the cell or selected range.

  2. Choose View more cell actions, then select Protect range.

  3. Set the description and permissions in the sidebar, then click Done.


  Both methods create the same protection, so choose whichever is faster for
  you.


  ## How to Lock a Whole Sheet Except Certain Cells


  Sometimes it's easier to lock everything and open only the cells people need
  to fill in. This setup suits form-style sheets, where a few fields change and
  the rest should stay fixed. If your header row should stay visible while
  people scroll, see [how to freeze rows in Google Sheets on desktop and
  mobile](https://www.3minread.com/how-to-freeze-rows-google-sheets).


  1. Open Data > Protect sheets and ranges.

  2. In the sidebar, choose the Sheet tab instead of Range.

  3. Tick Except certain cells, then select the cells that should stay editable.

  4. Set permissions the same way as before, then click Done.


  Everyone else on the sheet is now blocked or warned, depending on the
  permission you chose. You can reopen the sidebar at any time to change the
  exceptions.
mk2: >-
  ## Warning or Restricted Editing: Which Should You Use?


  The permission you pick decides whether people are stopped or just reminded.


  <table>

  <thead><tr><th>Criteria</th><th>Show a warning</th><th>Restrict who can
  edit</th></tr></thead>

  <tbody><tr><td>Blocks edits</td><td>No. People see a message and can confirm
  the change</td><td>Yes. Only you and the editors you add can change the
  range</td></tr><tr><td>Best for</td><td>Reminding a trusted team not to touch
  a formula</td><td>Headers, totals, and shared templates that must not
  change</td></tr><tr><td>Setup</td><td>One checkbox</td><td>Choose editors by
  email address</td></tr><tr><td>Risk if someone slips</td><td>Higher, since
  they can still go ahead after confirming</td><td>Lower for the protected
  cells</td></tr></tbody>

  </table>


  Our take: use warnings for light reminders in a small team that trusts each
  other. Use restriction for anything that would break a report if it changed.


  ## How Do You Let Teammates Edit Only Part of a Shared Sheet?


  This is the problem most team sheets run into. A sales lead wants reps to type
  numbers into one column while the formulas beside it stay untouched. The fix
  is a simple layout plus the right permissions.


  First, group every input cell in one block. For example, put all entries in
  columns B to D and keep the formulas in column E. Then protect column E with
  Restrict who can edit, and add only yourself as an editor. Reps type freely in
  B to D, and the formulas stay safe.


  Second, remember that protection only narrows access. Teammates still need
  edit access to the file itself, so share the file first and then protect the
  ranges.


  Some guides point out that non-adjacent cells can't be locked in one step, so
  you'd need to select and protect each group separately. Arranging inputs in
  one block avoids that hassle and makes the sheet easier to audit. For a second
  perspective from an institution, Stony Brook University's IT guide,
  [Preventing Others from Editing the Wrong Cells in a Google
  Sheet](https://it.stonybrook.edu/help/kb/protecting-information-in-google-sheets),
  is worth a read.
mk3: >-
  ## How to Test Your Protection as a Collaborator


  Most people set permissions and assume they work. Test them before your team
  relies on the sheet, and don't test from your own account. As the owner, you
  can always edit protected ranges, so a test from your login proves nothing.


  Use this checklist with a colleague or a second account that has edit access
  but isn't on your editors list:


  - Try typing in a locked cell. In restricted mode, the edit should be blocked.
  In warning mode, you should see a confirmation prompt.

  - Type a value in an input cell. It should save without any prompt.

  - Try to delete a formula in a locked column. The change should be blocked or
  flagged.

  - Open the sidebar and confirm that each description matches what the range
  does and that the editors list is current.

  - Write down what you found and fix any gap before you share the file widely.


  ## Keep Protection Working as Your Sheet Grows


  Protected ranges cover only the cells you selected. If rows or columns are
  added outside a protected range, those new cells may not be protected unless
  the range was designed to include them. It's an easy gap to miss.


  To avoid it, protect full columns, such as B:B, for data that grows downward.
  A full-column range covers every row, including the ones added next month.
  Avoid fixed ranges like B2:B50 for lists that will keep growing. If your list
  also contains duplicate entries after it grows, [these three methods for
  removing duplicates in Google
  Sheets](https://www.3minread.com/how-to-remove-duplicates-google-sheets) can
  help you clean it up.


  After any big change, such as adding a new section or inserting columns, run
  through the collaborator checklist again.


  ## How to Unlock Cells in Google Sheets


  1. Open Data > Protect sheets and ranges.

  2. Find the protection in the sidebar list.

  3. Click the delete (trash) icon next to it, or open it to change the editors
  instead.


  Removing protection doesn't change what's in the cells, so your formulas and
  values stay exactly as they were.
mk4: >-
  ## How to Review Every Protection in One Pass


  The sidebar lists every protected range and sheet in the file, so start there.
  Open each entry and record three things in a simple list: the range, who can
  edit it, and why it's protected. Any protection without a clear reason should
  be removed, since extra protections create confusion when someone needs to
  change the sheet.


  For larger files or teams that change often, Google's [Apps Script Protection
  class
  reference](https://developers.google.com/apps-script/reference/spreadsheet/protection)
  can add editors by email address. Instead of clicking through every range when
  someone joins or leaves, you can script the change. It takes some setup, so
  it's best for teams already comfortable with scripts.


  ## Keeping Shared Work on Track Beyond the Spreadsheet


  Once your protections are set, the sheet still has to do its main job: hold
  data. It isn't built to show who's working on which project or what has
  stalled. Some teams use a separate project tool for that.
  [continuu.it](https://continuu.it) is one option. Every project has a state,
  Active, Paused, Killed, or Completed, so stalled work doesn't sit in limbo.
  Tasks live inside each project, notes keep the context you'd otherwise have to
  rebuild, and killed projects move to a Graveyard. It also handles recurring
  routines and a calendar of real dates.


  It's a good fit for freelancers, students with long projects, and side-project
  builders. It isn't a replacement for a docs or wiki tool, so a team that needs
  shared documentation will still want something for that. There's a free plan,
  so you can see whether it suits you before committing.


  ## Can You Lock Cells From the Google Sheets App?


  Not on a phone. Protecting a range or sheet has to be done from a computer.
  The University of Michigan's IT knowledge base states that this can only be
  done using a computer, and that protection can't be set in the Google Sheets
  mobile app on Android or iOS. Use a desktop browser to set up protections,
  then check the results as a collaborator.
mk5: >-
  ## What Cell Protection Doesn't Protect


  Protection is useful for preventing accidents, but it isn't security. Google's
  [help page on protecting sheets and
  ranges](https://support.google.com/docs/answer/1218656?hl=en&co=GENIE.Platform%3DDesktop)
  says it shouldn't be used as a security measure. The main limits are:


  - Warning mode doesn't block edits. It only asks people to confirm.

  - Collaborators can still copy, paste, print, import, or export the data, so
  locked content can leave the file.

  - Each copy of a spreadsheet keeps the same protections, but the person who
  made the copy becomes the sole editor of it.

  - The file owner can always edit protected ranges, and editors can't remove
  the owner's access.


  For sensitive information, such as payroll or client details, keep it in a
  separate file with stricter sharing, limited to the people who truly need it.
  Cell protection works best for keeping a shared template tidy, not for locking
  away private data.


  ## Frequently Asked Questions


  ### How do I lock cells in Google Sheets?


  Select the cells, go to Data > Protect sheets and ranges, choose your
  permissions in the sidebar, and click Done. You can also right-click the cell,
  choose View more cell actions, and select Protect range.


  ### How do I lock a sheet but leave some cells open?


  In the Protect sheets and ranges sidebar, choose the Sheet tab, tick Except
  certain cells, select the cells that should stay editable, and set your
  permissions.


  ### What's the difference between a warning and restricting who can edit?


  A warning asks people to confirm before they edit, but anyone with access can
  still change the cells. Restricting who can edit blocks everyone who isn't on
  your editors list.


  ### Why can some people still edit protected cells?


  The usual reasons are that they're the file owner, they're on the editors
  list, or the range is set to warning mode rather than restricted. Check the
  sidebar to see which one applies.


  ## Key Takeaways


  - Set protections with Data > Protect sheets and ranges, or right-click and
  choose Protect range.

  - Use warnings for reminders and restriction for cells that must not change.

  - Arrange input cells in one block so the setup is easy to manage.

  - Test as a non-owner account before sharing the file.

  - Protection prevents accidents. It isn't a security tool.


  Ready for the next step? Try our guide to [creating a dropdown list in Google
  Sheets](https://www.3minread.com/how-to-create-dropdown-list-google-sheets) to
  keep your input cells clean.
---

