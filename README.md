# Inkwell 🪶

*A reader's ledger & commonplace book.*

**[Live site →](https://laurenkahn7.github.io/Inkwell/)**

Inkwell is a light academia–styled book tracker: log the books you're
reading, record pages day by day toward a daily and yearly goal, jot
notes on parchment in your own hand, and rate each book out of five ink
splashes.

![Inkwell screenshot](./screenshot.png)

## Why I built this

As a recent psychology graduate trying to get back into reading, I
kept running into the same problem: I'd start a book, lose momentum
after a few days, and never track enough to know whether I was
actually making progress. Existing trackers felt either bare (a
plain progress bar) or too social (built around reviews and
follower counts rather than the habit itself).

I wanted something that made the habit-formation side visible —
daily and yearly goals, a streak, a pace estimate that turns "I
should finish this" into an actual date — without turning reading
into a performance for other people. So I designed and built one for
myself.

## Features

- **Track progress** — add a book with its total page count, then log
  pages read each day. Each card's spine fills with gold as you go.
- **Daily & yearly goals** — set a pages-per-day target and a
  books-per-year goal, both with their own progress meters.
- **Finish-date estimate** — based on your recent pace, see roughly
  when you'll finish a book.
- **Notes on parchment** — a handwritten-style notes field for
  thoughts, quotes, and reviews on each book.
- **Rate in ink splashes** — a five-splash rating scale in place of
  stars.
- **Search & sort** — find a book by title or author, or sort by
  progress, title, or author.
- **Edit anytime** — fix a title, author, or page count after the
  fact.
- **Backup** — export your whole library to a JSON file and import it
  back in, so your notes and progress aren't stuck in one browser.

Everything is stored locally in your browser — no account, no server.

## Design process

This went through a few real iterations rather than a single build:

1. **First pass** — a dark academia interface with the core loop:
   add a book, log pages, see a progress bar.
2. **Aesthetic revision** — switched to a light academia palette
   after using the dark version for a few days and finding it a
   little heavy for daytime use.
3. **Handwriting over typing** — the notes field originally looked
   like a plain ruled notebook page. I changed it to a parchment
   texture with a handwritten font, because typed notes in a
   monospace font didn't feel like *my* reading notes.
4. **Usability pass** — after using it daily for a bit, I noticed I
   kept forgetting whether I'd already logged pages for a book that
   day, and had no way to fix a typo in a title after adding it. I
   added an "already logged today" indicator and inline editing to
   close both gaps.
5. **Data safety** — realized everything lived in one browser with
   no way out, so I added export/import as a manual backup path.

## Tech

Single-file HTML/CSS/JS app — no build step, no framework, no
backend. Data persists via browser storage. I designed the interface
and directed every product and UX decision; I used AI-assisted
development (Claude, Anthropic) to implement the code to spec.

## Credits

Idea, design, and direction by **[Lauren Kahn](https://github.com/laurenkahn7)**.
Built with AI-assisted development using **Claude** (Anthropic).
