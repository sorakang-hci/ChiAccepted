# Accepted

A web app for browsing the CHI 2027 programme one paper at a time. Swipe right on talks you want to see, and the app builds your schedule from them.

Entry for the CHI 2027 Digital Experience Competition.

## What it does

- **Swipe:** each paper is a card with a short profile (TL;DR, one surprising result, who it is for). Tap for a plain-language summary, the full abstract, and the authors. Right to like, left to pass.
- **Matches:** liked talks form a schedule at the level of individual talks. Overlapping talks are flagged so you can pick one. Gaps of 30+ minutes show other talks in that window. Back-to-back talks in different rooms get a warning. Passed papers stay in a separate list.
- **Your type:** after three likes, a four-letter "CHI Type" based on the papers you liked compared with the whole programme.
- Private notes per talk and calendar (.ics) export.

## Accessibility

- Every swipe has a button and a keyboard equivalent (← pass, → like, Z undo, Space next card page).
- Screen reader labels on cards and controls, and announcements for actions.
- Respects the reduced-motion setting. Light and dark mode.
- Body text in Atkinson Hyperlegible.

## Privacy

No accounts and no server. Likes, notes, and schedules are stored in the browser's localStorage on the attendee's device only.

## Data

This prototype uses demo data: 9 papers from the CHI 2026 programme (titles and abstracts as published, author names replaced) and 45 made-up papers with made-up authors and institutions. Dates are moved to CHI 2027 (10–14 May, Pittsburgh). Card text (profile, summary, CHI Type tags) is written by hand for the prototype.

Not yet implemented: loading the official programme JSON and live update API, and generating card text from abstracts in bulk.

## Run

It is a single static file. Open `index.html` in a browser, or serve the folder with any static host (for example GitHub Pages).

## Built with

Plain HTML, CSS, and JavaScript. No libraries. Fonts from Google Fonts (Bricolage Grotesque, Atkinson Hyperlegible). Built with help from Claude (Anthropic).

## License

MIT
