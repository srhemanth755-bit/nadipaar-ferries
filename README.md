# Task 2: Bug-Fix Sprint with a Fix Log

> **For your certificate you only need the steps in START-HERE.md.** This file describes the full project. It is optional.

**Field:** Web Development · **Level:** Foundation · **Time:** about 12 hours
**Organisation:** Nadipaar Ferry Co-operative (fictional), Bhuvanghat

> Data notice: all data is synthetic and created for Torodo. Nadipaar Ferry Co-operative, its jetties, timetable, fares, tickets and reporters are made up.

---

## The situation

Nadipaar Ferry Co-operative (fictional) runs passenger boats between Bhuvanghat town, both banks of the Sonmati river and three river islands. A volunteer built the co-operative's small website and then moved away. Since then, ticket counter staff, the office manager and passengers have reported problems. The office collected **16 tickets**.

You are the new junior web developer. Your job is to work through the ticket list like a real maintenance sprint:

- **Reproduce** each problem in the browser.
- Find the **root cause** (the real reason, not just the symptom).
- Make the **smallest fix** that solves it, with **one commit per ticket**.
- **Close** tickets that are not bugs, with a reason.
- Record everything in a **fix log** the office manager can read.

The office likes the current look. Do not redesign the site; fix what the tickets describe.

## What is in this kit

| File | What it is |
| --- | --- |
| `starter/` | The website exactly as the volunteer left it. Copy everything inside it into your repository. |
| `starter/index.html` | Home page: next boats box, service status, notices in Hindi and English. |
| `starter/timetable.html` | Three timetable tables (61 rows) and a Print button. |
| `starter/fares.html` | Fare table and a link to the PDF fare chart. |
| `starter/jetties.html` | A photo and a section for each of the 8 jetties, with a jump list. |
| `starter/css/style.css` | All screen styles. |
| `starter/css/print.css` | Print styles. Empty for now. |
| `starter/js/menu.js` | Opens and closes the menu on phones. |
| `starter/js/next-ferry.js` | Fills the "Next boats from Bhuvanghat" box. |
| `starter/img/`, `starter/docs/` | Logo, jetty illustration and the one-page fare chart PDF. |
| `tickets.md` (and `tickets.csv`) | The 16 tickets: who reported it, page, device, priority and what they saw. |
| `handover-note.md` | The previous volunteer's note. Read it: it contains clues. |
| `print-spec.md` | Exactly how the office wants the printed timetable to look (ticket WEB-113). |
| `FIXLOG-template.md` | The fix log table to copy into your repository as `FIXLOG.md`. |

Some tickets describe the same problem. Some are not bugs at all. One problem has two causes, and you only see the second after fixing the first.

## What you need (all free)

- Chrome or Edge, with the developer tools (press F12).
- A code editor such as VS Code.
- Git and a free GitHub account, with GitHub Pages.
- Optional: the free W3C Nu HTML Checker at `validator.w3.org/nu`.

### Developer tools you will use

- **Device toolbar** (Ctrl+Shift+M): set the width to 360 px to see the site like a phone.
- **Elements and Styles**: see which CSS rule wins and which rules are crossed out.
- **Console**: JavaScript errors appear here in red.
- **Sensors** (three-dot menu, More tools, Sensors): under Location choose a preset city such as Tokyo, or "Other" with the time zone id `Asia/Dubai`, to see what a phone set to another time zone sees.
- **Rendering** (More tools, Rendering): "Emulate CSS media type: print" shows print styles on screen. Ctrl+P shows the real print preview.

## Steps

1. **Set up.** Create a public GitHub repository. Copy the contents of `starter/` into it and make your first commit ("Initial site from handover"). Turn on GitHub Pages (Settings, Pages, deploy from the `main` branch, root folder) and open the live site.
2. **Read everything first.** Read `handover-note.md`, all of `tickets.md` and `print-spec.md`. Copy `FIXLOG-template.md` into your repository as `FIXLOG.md`.
3. **Triage.** For each ticket, decide: is it a real bug, a duplicate, a feature request, not a bug, or something you will not fix? Fill in the Status column first.
4. **Reproduce before you fix.** For each real ticket, make the problem happen yourself, on the live site or locally, at the device and width in the ticket. Note how you reproduced it.
5. **Find the root cause.** Use the developer tools. Ask "why" until you reach the line of code that causes it. Write the cause in one or two sentences.
6. **Fix it, one ticket at a time.** Make the smallest change that fixes the cause. Commit it with the ticket number first, for example `WEB-110: zero-pad the next boat times`. Push and check the fix on the live site.
7. **Do the print ticket (WEB-113)** in `css/print.css` (and a small addition to `timetable.html` if needed), following every rule in `print-spec.md`. Save the print preview as a PDF and add it to the repository as `print-preview.pdf`.
8. **Close the other tickets.** Duplicates, "won't fix" and "works as intended" need a short reason and evidence (for example, the line on a page that shows why).
9. **Finish the fix log.** Every ticket has a status, a root cause, the fix, how you checked it and a link to its commit. Add a `README.md` whose first line is your GitHub Pages link.

## Deliverables

- A public GitHub repository with:
  - the fixed website, published with GitHub Pages;
  - one commit per fixed ticket, each message starting with the ticket number;
  - `FIXLOG.md` with all 16 tickets filled in;
  - `print-preview.pdf` (the Chrome print preview of `timetable.html`, saved as PDF);
  - `README.md` with your GitHub Pages link on the first line.

## How to submit

Submit **one link**: your public GitHub repository, for example `https://github.com/your-name/nadipaar-website`. The first line of its `README.md` must be the live GitHub Pages link. Open both in a private browser window to check they work without logging in. Do not upload files anywhere; Torodo only takes links.

## Acceptance criteria (what the reviewer checks)

1. The repository is public, GitHub Pages is live, and the README's first line links to it.
2. `FIXLOG.md` covers all 16 tickets. The three non-bug tickets are closed with the right status and a reason, and each fixed ticket has a root cause (not just a symptom) and a commit link.
3. The commit history has at least 13 commits that start with a ticket number, and each one changes only what that ticket needs.
4. On the live site at 360 px width: no page moves sideways, the menu opens **and** closes, each timetable scrolls sideways inside its own box, and the header stays at the top while scrolling.
5. On the live site: the fare chart PDF opens, the Lohapul link jumps to Lohapul, the photo is not distorted, the badges are green, amber and red with their words, the next boat times show `HH:MM`, and the Fares page has a proper title.
6. `print-preview.pdf` (and Chrome's print preview) follows `print-spec.md`: landscape, only the timetable, a print-only line at the top, readable black column headings, each route on a new page, no cut columns, headings repeated on a second page.
7. In the code, the Hindi notice has `lang="hi"`, and `next-ferry.js` works out the time and the weekday in Indian time whatever the device's time zone.

## Check yourself before you submit

- For WEB-103, after your first fix, did you tap Menu **twice**? What happened the second time, and why?
- WEB-104 works when you open the files on your own laptop. Why does it fail on GitHub Pages, and could the same thing happen with an image or a CSS file?
- Which line in the handover note caused WEB-105, and does your fix for WEB-105 also change WEB-102?
- For WEB-106, which two rules have the same specificity, and how does the browser choose between them?
- In Sensors, set a location with the time zone id `Asia/Dubai` and reload. Does the next boat box still show the right boats?
- Is every one of the 16 tickets in your fix log, including the three you did not change?
