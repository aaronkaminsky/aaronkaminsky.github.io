# Site roadmap

Started 2026-11-28. Not a commitment to build everything here, just ideas in a rough order.

## Intent

- **Audience today:** me and friends. Over time it may become something I share with recruiters and professional contacts.
- **Feel:** peaceful and thoughtful. Useful information and links that are easy to find. No clutter, no cringe.
- **Inspiration:** Patrick Collison's bookshelf and open-questions pages (quiet, about ideas rather than self-promotion). Will Larson's writing (lethain.com) is the long-term aspiration.
- **Not wanted:** "now" pages and self-marketing styles (e.g. sive.rs/now, craigmod.com) feel too self-promotional. Today-I-learned notes aren't cringe, but they don't interest me.
- **Scale:** fewer than 5 projects. The single-card layout can stay; re-architect only if that changes.

## 1. Small fixes

- Add Earmark (https://github.com/aaronkaminsky/earmark) to `_data/projects.yml`, with a visual cue that it links to source rather than a live app.
- Add a one-line description to each project.
- Add Open Graph / Twitter card tags so shared links show a title, description and image.
- Add a custom 404 page using the same glass card.

## 2. Bookshelf page

A curated page in the spirit of patrickcollison.com/bookshelf, linked quietly from the homepage.

- **Contents:** what I'm currently reading (Earmark status `in_progress`), plus my 5-star books with notes. The page grows as I add ratings and notes in Earmark.
- **Categories**, roughly: sci-fi/fantasy, science & technology, history, personal stories, philosophy, business. Hide empty categories.
- **Categories live in Earmark** (decided): add a user-assigned category field, pre-filled with a suggestion derived from the book's `subjects`. Considered and rejected: guessing categories from `subjects` at export time (too noisy, no way to override), and a hand-edited mapping file in this repo (curating in two places would drift).
- **Data flow** (decided): Earmark stays local, not hosted. A script on my machine runs weekly-ish, exports the curated set to a data file in this repo (e.g. `_data/bookshelf.yml`), commits and pushes. GitHub Pages rebuilds.
- **Open: notes privacy.** Earmark has a single `notes` field that is also used privately. Options: a separate "public note" field, or a warning in Earmark that notes on 5-star books are public. Decide when implementing.
- **Open (to settle at implementation):** where the export script lives (Earmark repo vs this one), the export format, and how covers are handled.

## 3. Open questions page

A short, hand-written list of things I'm thinking about, in the spirit of patrickcollison.com/questions. Low maintenance, update whenever I like.

## 4. Writing (someday)

Long-form writing in the style of Will Larson, when I have the time and energy. Jekyll supports posts natively, so nothing needs building until the first piece exists.

## 5. Professional framing (when sharing with recruiters)

Name, role and a short bio on the page. The description in `_config.yml` ("Technical Architect | ...") currently appears only in metadata.

## 6. Hosted Earmark (after the tenancy decision)

Once I decide how to handle state (multi-tenant DBs may be more work than they're worth), replace the source link with a live one. `scripts/seed-demo.ts` could seed a public demo.
