# Italiano — Von's Italian practice app

A single-page web app for daily Italian practice, built from your tutor's worksheets and your
grammar textbook. Runs on your iPhone home screen, works offline, costs nothing to host.

## Put it on your phone — 5 minutes, one time

1. Go to <https://github.com/new>. Name the repository `italiano`. Set it to **Public**
   (GitHub Pages needs Public on a free account). Don't add a README. Click **Create**.
2. On the new empty repo page, click **uploading an existing file**.
3. Drag in **everything** from this folder — `index.html`, `manifest.webmanifest`, `sw.js`,
   the three `icon-*.png` files, and the whole `content` folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment → Source* choose
   **Deploy from a branch**, branch **main**, folder **/ (root)**. Click **Save**.
5. Wait ~1 minute, then open `https://<your-github-username>.github.io/italiano/` in **Safari**
   on your iPhone.
6. Tap the **Share** button → **Add to Home Screen**. It now opens like a normal app,
   full screen, no browser chrome, and works with no signal.

## Daily use

Open it, tap **Start**. About 10 minutes a day is the right dose.

Type your answers rather than tapping through — producing the word is what makes it stick.
Accents are forgiven: type `perche` and it counts as correct, but the app tells you the
accent belongs there.

## What's inside

| Deck | Size |
|---|---|
| Vocabulary | 1,226 words and expressions, each noun with gender, article and plural |
| Verbs | 113 verbs × 6 persons = 678 separately-tracked conjugation cells |
| Sentences | 878 fill-in items — 259 from your own tutor's worksheets |
| Grammar tables | bello / buono forms, and the bello-buono-bene distinction |

Six card types are mixed into every session: English→Italian production, article + gender,
full-paradigm conjugation for irregular verbs, conjugation by person for regular verbs, typed
cloze, and tap-to-choose items for the `andare`/`venire` and `sapere`/`potere` distinctions.

### The scheduler

FSRS-4.5 with a same-day short-term step. Each card carries its own stability and difficulty,
and the interval is computed from your actual recall probability rather than a fixed ladder.
Target retention is adjustable in Settings (85 / 90 / 95%).

**Conjugations are scheduled per cell, not per verb.** `andare/voi` and `andare/io` have
separate histories, because irregularity is cell-specific — there's no point drilling `vado`
when what you actually miss is `andate`. 168 of the 678 cells are flagged irregular.

**The 34 irregular verbs are drilled as a full paradigm.** Instead of one person at a time,
you type all six present-tense forms of the verb in one go — that's the actual memorization
problem with irregular verbs, so that's what gets rehearsed. Each person still keeps its own
scheduling history under the hood: if you get `voi` wrong but the other five right, only `voi`
relapses to "due again soon" — the five you got right keep whatever grade you gave the review
(so a confident "Easy" still pushes the forms you know further out, even in the same sitting as
one you're shaky on). The 79 regular verbs are still drilled one person at a time, since their
forms are rule-based rather than something to memorize by rote.

### Progress screen

- Reviews, overall accuracy, day streak
- 14-day activity
- **Conjugation heatmap** — every verb × every person, coloured by accuracy, weakest verbs at
  the top. A red ring marks an irregular cell you're under 60% on. That list is exactly what
  to bring to your next lesson.
- Weakest topics, ranked

### Where your tutor's answer key was wrong

Ten worksheet answers were wrong in the source (`devete` for *dovete*, `deviamo` for
*dobbiamo*, `vieni` where the subject is third person, one blank left as `???`). The app
teaches the correct form and shows an amber note explaining what the worksheet said, so you
can see the discrepancy instead of absorbing it.

## Adding new material from your tutor

Drop the new worksheet into the `Von Italian Learning` folder and tell Claude "new Italian
material". The decks get regenerated and you replace the files in `content/`.

Your progress survives this. Card identity is derived from the *content* of each item, not
from its position in the file, so re-numbered or re-ordered decks don't reset anything. Only
editing an item's actual text retires that one card.

After replacing content files, bump `VERSION` in `sw.js` (currently `v2`) so the service worker
fetches the new decks instead of serving the cached ones.

## Backing up

Settings → **Export progress** writes a JSON file. Worth doing occasionally — progress lives
in Safari's local storage, which iOS can clear if you're very short on space or if you clear
website data. **Import progress** restores it, on any device.

## Notes

- **Audio** uses your iPhone's built-in Italian voice — no account, no API key, works offline.
  If nothing plays, check Settings → Accessibility → Spoken Content → Voices → Italian on the
  phone itself.
- **Nothing leaves your device.** No accounts, no analytics, no network calls after load.
- Tested at iPhone width in Chromium: a Playwright suite (`test_app.js`) covering content
  counts, the full-conjugation card end-to-end (rendering, grading, per-cell scheduling,
  due/new tracking), a fix to a pre-existing double-counting bug in accuracy tracking, and a
  smoke check that the older card types still work. Run it with a local server:
  `python3 -m http.server 8899` in this folder, then `node test_app.js`.
