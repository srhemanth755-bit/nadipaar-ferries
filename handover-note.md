# Handover note

From: the previous volunteer developer
To: whoever takes over the website
Date: 30 November 2026

Hi! I built this site for the co-operative in my free time and I am moving to another city, so here is what you need to know.

## How the site works

- Plain HTML, CSS and a little JavaScript. No framework, no build step.
- Four pages: `index.html`, `timetable.html`, `fares.html` and `jetties.html`.
- All styles are in `css/style.css`. `css/print.css` is only loaded when printing, and it is empty for now.
- `js/menu.js` opens the menu on phones. `js/next-ferry.js` fills the "Next boats" box on the home page. It reads the phone's own clock.
- The site is published with GitHub Pages from the `main` branch.

## Things I changed recently

- 28 November: people said the page moved sideways on phones, so I added `overflow: hidden` to `.page`. It looked fine on my laptop afterwards.
- 26 November: I renamed some files to lower case to keep things tidy. Everything still worked when I opened the files on my Windows laptop.
- I moved the scripts into the `<head>` so they are all in one place.

## What the office asked for

- Please do **not** redesign the site. The office likes the look. Fix what the tickets describe and nothing more.
- Make **one commit per ticket**, with the ticket number at the start of the message, for example `WEB-110: zero-pad next boat times`. The office manager reads the commit list to see what changed.
- Printing the timetable matters a lot to them: it goes on the notice board at every jetty. See `print-spec.md`.

Good luck, and thank you for helping the co-operative.
