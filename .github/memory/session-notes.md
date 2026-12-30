# Session Notes — voyager-RN

A running log of key decisions, fixes, and context from each AI coding session. Add new entries at the top.

---

<!-- Add new entries below this line, newest first -->

### [2026-12-30] — Align responsive store badges
- **What**: Adjusted hero and footer store-badge groups so wrapped rows share a left edge; offset the Google badge image to account for its transparent left padding.
- **Why**: At narrow widths, individually centered wrapped rows made the badges appear misaligned.
- **Impact**: Both badges remain centered as a group when side by side and align when wrapped.

### [2026-12-30] — Add landing-page account deletion request
- **What**: Added account-deletion instructions and a support email request link in the RN web landing-page footer, using `https://travalpass.com/#account-deletion`.
- **Why**: Replace the invalid retired-domain URL in the Google Play Data safety declaration with a working request path on the active landing page.
- **Impact**: Footer link deep-links to the request instructions; the signup sticky bar is suppressed on that fragment. Store badges are optically normalized for equal visible height.

### [2026-05-11] — Memory system initialized
- **What**: Created `.github/memory/` system to persist knowledge across sessions
- **Why**: Reduce repeated context-gathering at the start of each session
- **Impact**: Agents should read `patterns-discovered.md` before starting work
