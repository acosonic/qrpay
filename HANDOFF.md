# HANDOFF.md — picking up work on qrpay

Read this before you start work in this repo. It fills the gap between sessions. Claude session transcripts do not survive here, and the project memory dir was empty as of 2026-09-25. **Update the "Status log" section at the end of your session** so the next agent doesn't have to reconstruct history from `git log`.

## 1. Orient (do this first, ~2 minutes)

```bash
cd /home/acop/websites/qrpay
git fetch -q && git status -sb          # must be clean and in sync with origin/main
git log --oneline -15                    # recent intent lives in commit messages
grep -n "CACHE_VERSION =" service-worker.js
```

Then read, in this order:

1. `CLAUDE.md`: architecture, NBS IPS rules, the security stance, and the gotchas. It's authoritative.
2. This file's **Open items** and **Status log**.
3. `ikonica.md`, but only if you touch icons.

If a previous session's context matters, the user's prompts (not the answers) are in
`~/.claude/history.jsonl`. Filter them by `"project":"/home/acop/websites/qrpay"`:

```bash
grep '"project":"/home/acop/websites/qrpay"' ~/.claude/history.jsonl | tail -30 | cut -c1-300
```

## 2. Ground rules (the owner's preferences, learned the hard way)

- **The user writes in Serbian. Answer in Serbian.** Keep the UI in Serbian. Code comments and docs are English.
- **`main` is the live deploy** (GitHub Pages → `https://acosonic.github.io/qrpay/`). Every push to `main` goes straight to production. **Commit or push only when the user asks** ("pushuj na github").
- **Bump `CACHE_VERSION` in `service-worker.js`** for every change to `index.html`, `postal-codes.js`, `manifest.json` or the icons.
- **Don't remove UI elements to fix a layout problem.** In a past session, a card-width bug got "fixed" by removing the card borders. The user rejected it twice. The accepted fix kept both boxes and only widened the inner card (`c744cf0`). Make the smallest visual change that actually answers the request.
- **Visual tweaks are iterative.** If the user says "za nijansu jače", make a real, visible step. Earlier sessions needed three commits because the first bumps were too subtle.
- **Payment correctness beats UI.** If a bank app rejects a QR, validate the IPS string against the NBS rules and a real validator message before you touch anything else.
- No CDN scripts, analytics, Google Fonts or build step. See the security stance in `CLAUDE.md`.

## 3. How to verify a change

- **Run locally:** `python3 -m http.server 8765` in the repo root, then open `http://localhost:8765/`. Test from a subpath too if you touched any path handling. Paths must stay relative.
- **IPS string check:** generate a QR, then copy the IPS string (or decode the PNG) and confirm:
  - field order is `K|V|C|R|N|I|P|SF|S|RO`
  - `R` is exactly 18 digits
  - `I` is **always present** (`RSD0,00` when the amount is blank)
  - `SF` matches `^[12]\d{2}$`
- **Debug account the user supplied:** `105-0814031002593-25` → `105081403100259325`.
- **Real-world test:** only the user can scan with a Serbian bank app. Ask them to, and don't claim "it works in the bank app" yourself.
- **Screenshots:** see "Screenshot regeneration" in `CLAUDE.md`. The script lives in `/tmp/qrpay-shots/` and may be gone. Rewrite it if needed.

## 4. Open items (as of 2026-09-25)

- [ ] **Confirm with the user** that QR codes carrying `I:RSD0,00` (blank amount) now pass the bank app. This was the last topic on 2026-05-28 (commit `6d63715`), and the outcome is unknown.
- [ ] `README.md` line ~48 says `qrcode-generator` comes from "(cdnjs)", but it has been self-hosted since `974967e`. Fix that wording.
- [ ] Earlier the user asked for a link to the GitHub repo "u about sekciji" and in the app. The in-app footer link exists (`index.html`, "Izvor: GitHub"). Check whether the GitHub repo's **About** section (website field) points to `https://acosonic.github.io/qrpay/` (`gh repo view acosonic/qrpay --json homepageUrl`). Don't change it without asking.

## 5. Status log

Newest first. Add one entry per session: date, what changed (commits), and what's left open.

### 2026-12-18
- A bank app reported "nije u ispravnom formatu" for reference `2415/26`. The NBS validator showed `/` is not allowed in RO. RO is now sanitized (separators → `-`), capped at 25 chars (was 35), and omitted when only the model remains. Eight variants pass the NBS validator. `3-III` (`RO:003-III`) also passes. SW `v31`.
- Parser: Belgrade delivery-zone postal codes (11077) were not recognised, "TR:" stuck to the bank, and "…when paying: 2415/26" landed in the name. Added reference extraction, account-label stripping, a postal-code fallback via known city names, a bare city-name piece, and `;` / ` / ` separators. Test cases live in the session's `cases.js` pattern: puppeteer → `parsePastedText(t)` on 7 inputs (see CLAUDE.md parser section).
- Discussed an optional in-browser LLM (WebLLM/transformers.js, Qwen2.5 1.5B) for messy input. **Not built.** The idea is that the model only proposes fields and the validators decide. A cloud API was rejected because payment data must stay in the browser.
- Generated `qr-maglian-predracun-2415-26.png` in the repo root (not committed).

### 2026-10-12
- Made a QR from a photo of a paper payment slip (Intersec Team DOO, 1.950 RSD, school security 2026/27). The output PNG is in the repo root, not committed.
- Fix: opening a share link (or a saved code) left the fields hidden in the collapsed `#more-fields`, so only Iznos looked filled. `fillFormFromData()` now opens it whenever recipient data is present. SW bumped to `v30`.
- Quotes are now stripped from all IPS text fields (`stripQuotes()`), because the user reported they aren't allowed. Reference `3-III` is emitted as `RO:003-III`, which passes the format check because model 00 has no checksum. The NBS validator accepts it (checked 2026-12-18).

### 2026-09-25
- Reconstructed history. The old session transcript was gone, so this came from `history.jsonl` and `git log`.
- Created this `HANDOFF.md`. Corrected `CLAUDE.md`, which still said an empty amount omits `I`.

### 2026-05-28
- A bank app rejected the QR with "neispravan broj računa". The validator's actual complaint was `Mandatory tag: I is not specified`.
- Fix `6d63715`: always emit `I`, using `RSD0,00` when the amount is blank. The amount label in the UI explains this.
- The user then asked to decode a QR image. The result is not recorded.

### 2026-05-13 → 05-15
- Flag-colored tri-band background gradient, stronger on the dark theme (`018e5a1`…`668c21f`).
- Saved-codes layout: grid on wider screens. Both card boxes are kept and the inner card is widened (`c744cf0`).
- Security hardening: self-hosted JS, disclaimer gate with a checkbox, and notices (`974967e`, `7d90da2`).
- Parse-hint summary, auto-open of required fields, SVG icons (`3e477ec`).
- Deploy canonicalized to GitHub Pages (`d716dfa`).
- The `pwa-static-mobile` skill (for PWAs like qrpay/parking/fiskalac) came out of this work.
