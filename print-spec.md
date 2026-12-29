# Print specification: timetable.html

From: Office manager, Nadipaar Ferry Co-operative (fictional)
For: ticket WEB-113

We print the timetable on our office printer (A4, black and white) and pin it on the notice board at every jetty. Passengers read it from about one metre away.

## The printout must

1. **Page:** A4, **landscape**, with 12 mm margins.
2. **Show only the timetable.** Hide the alert strip, the header and menu, the footer and the "Print this timetable" button.
3. **Add a line at the top** that shows only in print, never on screen:
   `Nadipaar Ferry Co-operative - Timetable from 1 January 2027 - printed from nadipaar.example/timetable.html`
4. **Black on white.** No background colours or shading. Column headings must be clearly readable in black (today they come out blank). Use thin black or dark grey lines between rows.
5. **One route section per page.** Each of the three route sections starts on a new page. The first one starts on page 1.
6. **Tables fit the page width.** No cut-off columns. Nothing scrolls on paper.
7. **Long tables:** if a table runs onto a second page, the column headings repeat at the top of that page, and no row is split across two pages.
8. **Readable from one metre:** times at least 11 pt, route headings at least 16 pt.
9. **Footnotes stay** (for example the Friday 05:40 note) and print with their table.

## How we will check

Chrome: open `timetable.html`, press Ctrl+P, choose "Save as PDF", A4, and leave "Background graphics" unticked. The preview should show every rule above. About 4 pages in total is expected.
