# Agent Memory — voyager-RN

This directory persists knowledge across AI coding sessions for the **TravalPass React Native (Expo)** project.

## Files

| File | Purpose |
|------|---------|
| `session-notes.md` | Running log of key decisions, fixes, and context from each session |
| `patterns-discovered.md` | Reusable patterns, anti-patterns, and project conventions |
| `scratch/working-notes.md` | Temporary notes for the current in-progress session |

## How to Use

**At the start of every session:**
1. Read `patterns-discovered.md` for known patterns and pitfalls
2. Skim `session-notes.md` for recent context

**During/after work:**
1. Append to `session-notes.md` with the date, what changed, and why
2. Add to `patterns-discovered.md` when you discover a new reusable pattern or anti-pattern

### Entry format for session-notes.md
```
### [YYYY-MM-DD] — [Short description]
- **What**: Brief description of what changed
- **Why**: The reason / root cause
- **Impact**: What else was affected or could be affected
```

## What Belongs Here

✅ Bug fixes with root cause that could recur  
✅ Patterns that differ from what a generic AI would guess  
✅ Known anti-patterns and what happened when they were tried  
✅ Firebase / API contract quirks  
✅ Environment-specific gotchas (iOS vs Android, EAS quirks)  

❌ Code (keep it in `src/`)  
❌ Long explanations that belong in `README.md` or `docs/`  
❌ TODO lists (use GitHub Issues)  
