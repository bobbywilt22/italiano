# Italian study app — Phase 1 content review (updated)

**Date:** 2026-08-15
**Status:** extraction complete for all 31 source files, verified twice, awaiting your review.

Built from everything in your `Von Italian Learning` folder, including the 12 files you added
today. Nothing in that folder was modified.

---

## Totals

| Deck | Items | Change from first pass |
|---|---|---|
| `vocab.json` | **1,089** words and expressions | +65 |
| `verbs.json` | **113** verbs × 6 persons = **678** cells | +43 verbs |
| `cloze.json` | **842** sentences (**937** blanks) | +175 |

Cloze sources: **259 from your tutor's own worksheets**, 583 from the textbook units.
48 grammar topics.

---

## What the new documents added

### Four new grammar topics

**`piacere` and the verbs that behave like it.** The biggest addition — a reversed
construction where the thing liked is the grammatical subject. `Mi piace la pizza` is
literally "the pizza is pleasing to me." The deck now carries `piacere`, `servire`,
`mancare`, `bastare`, `interessare`, each flagged `construction: impersonal` so the app can
drill them in their real form (`piace` + singular/infinitive, `piacciono` + plural) rather
than as an ordinary conjugation table. 8 practice items.

**`andare` vs `venire`.** A deixis distinction English doesn't force you to make — `venire`
is motion toward the listener or the point of reference, `andare` is motion away. 22 items,
including 10 situational ones ("you phone your mother who lives in the USA — which do you
say?"). These are the kind of thing that quietly marks you as a non-native, so they're worth
the drill time.

**`sapere` vs `potere`.** Skill versus permission/opportunity. 24 items, including the 8
A/B classification pairs (*Marco non sa fumare* vs *In ufficio non si può fumare*).

**`bello` / `buono` / `bene`.** Outward appearance vs. inherent quality vs. adverb. 8 items.

### 43 new verbs

- **Irregulars from your tutor's `VERBI IRREGOLARI COMUNI` sheet:** `cogliere`, `sciogliere`,
  `sedere`, `tacere`, `riempire`, `produrre`. That sheet is a 26-verb superset of the modal
  and irregular-present tables you already had, so it supersedes rather than duplicates them.
- **The `-arre` / `-orre` / `-urre` families:** `trarre`, `porre`, `condurre` — with their
  derived-verb lists (`proporre`, `supporre`, `imporre`, `esporre`, `comporre`, `opporre`;
  `ridurre`, `indurre`, `introdurre`, `riprodurre`; `sottrarre`, `attrarre`, `distrarre`,
  `estrarre`, `contrarre`) and 13 idioms in the vocabulary deck. This also correctly
  reclassifies `tradurre` — it's second-conjugation (`voi traducete`, not `traducite`).
- **16 regular `-ere` verbs** from the `-ERE` worksheet: `prendere`, `vedere`, `mettere`,
  `chiedere`, `rispondere`, `chiudere`, `ricevere`, `correre`, `ridere`, `temere`,
  `crescere`, `ripetere`, `spendere`, `vincere`, `fingere`.
- **13 regular `-are` verbs** and `aprire`.

Priority-1 verbs are now: essere, avere, andare, dare, fare, stare, potere, volere, dovere,
bere, sapere, dire, uscire, venire, piacere.

### New vocabulary

The 21 picture nouns from your labelled worksheet (`treno`, `nuvola`, `albero`, `bicchiere`,
`matita`, `orologio`…), the `trarre`/`porre`/`condurre` idiom sets, the `piacere` formulas,
and ~20 nouns and expressions picked up from the exercise sentences (`portafoglio`,
`ciambella`, `costume da bagno`, `essere raffreddato`, `avere sonno`, `se non sbaglio`).

---

## Your tutor's answer keys contain errors — 10 recorded

This is the most important thing in this update. Several of the new worksheets came with
answers already filled in, and some of those answers are wrong. The app stores the **correct**
form and records what the source said, so you can see the discrepancy rather than silently
learning the error.

| Worksheet | Printed | Correct | Why |
|---|---|---|---|
| DOVERE key, item 1 | `devete` | **dovete** | Not an Italian form |
| DOVERE key, item 3 | `deviamo` | **dobbiamo** | `dovere` has an irregular `noi` |
| POTERE key, item 6 | `puoi` | **posso** | The clause is `…perché non ho i soldi` — first person |
| andare/venire, 12 | `vieni` ×2 | **viene** ×2 | Subject is *la signora Rossi* |
| andare/venire, 11 | `???` | **vado** | Left unanswered in the source |
| andare/venire, 9 | (blank) | **venite** | Left unanswered |
| andare/venire, 5 | `Vengo` | **Vado** | The theatre is away from the listener — this is exactly the deixis the exercise teaches |

Two more are transcription-level (`caffé` → `caffè`, a cue printed as `(prende)` for
`prendere`), and one is a judgment call flagged in the file.

Worth mentioning to your tutor. The `devete` / `deviamo` pair in particular is the kind of
thing that will stick if you drill it.

---

## Verification

Two independent adversarial passes, one per batch.

**First batch:** 28 defects found, all fixed — a bad `dare` variant, four answer keys that
required typing `Perchè` with the wrong accent, `colonna vertebrale` glossed as "spinal cord"
(that's *midollo spinale*), and false friends (`largo` = wide, not "large").

**Second batch:** all 258 new verb forms checked and **zero errors found** — including
`trarre` (traggo/trai/trae/traiamo/traete/traggono), `piacere`, and the `mancare` h-insertion.
All 175 new cloze items checked: person agreement, all 24 sapere/potere judgments, all 22
andare/venire deixis calls, and all 18 choice-items correct. Four minor fixes applied:

- `Ho male di testa` → `ho mal di testa` (the idiom, in a carrier sentence)
- `dove Gianna è` → `dov'è Gianna` (Italian inverts embedded interrogatives)
- Dropped an accepted variant that would have let you reinforce the wrong deixis
- Two mass nouns had plurals that aren't used in practice

---

## Still open for your judgment

1. **`bello`/`buono` form tables are missing.** The six-page deck your tutor gave you has the
   rule box and the exercises but no table of `bel / bello / bell' / bei / begli / belle` or
   `buon / buono / buon' / buona`. Those forms are essential and the app should drill them —
   I can build a clean set, or you can ask her for the missing page.

2. **Free-production exercises were skipped** — the "write five sentences using *bello*"
   pages, the 20 English→Italian `piacere` translations, and the textbook's translation
   exercises. There's no single right answer to match against. Worth adding later as a
   self-graded mode if you want it.

3. **Nationality adjectives** (Unit 8, ~55 rows) still skipped — source has no English column
   and misspells several.

4. **`perché` vs `perchè`.** Both your textbook and the `NUMERI` sheet use the grave accent.
   I've standardized on the acute, which is standard. Worth a word with your tutor.

---

## Next

On your go-ahead, Phase 2: the app itself — three drill modes over these decks, FSRS spaced
repetition, typed answers with accent tolerance, Italian text-to-speech, cell-level
conjugation tracking, the stats screen, and a fourth card type for the new choice-based
deixis items. Then GitHub Pages setup so it lands on your iPhone home screen.
