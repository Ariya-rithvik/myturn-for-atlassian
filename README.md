# MyTurn for Atlassian

**Every voice belongs in the team.**

An accessible workplace communication platform integrated into **Jira** via **Atlassian Forge**, paired with a private local AI communication studio so people with speech or communication disabilities — and people who use sign language — can participate in daily stand-ups, sprint planning, code reviews, incident calls, and Jira issue collaboration on their own terms.

> **Transparency note:** This project adapts an earlier Amazon Hacks prototype (`docs/README-AMAZON-LEGACY.md`). It adds substantial original Atlassian Forge modules (`jira:issuePanel`, `jira:issueAction`, `jira:globalPage`), a persistent warm MuseTalk 1.5 local worker, offline Piper neural voice integration, landmark-aligned portrait setup, and a redesigned accessible three-mode studio for **Codegeist 2026**. See [docs/CODEGEIST-SUBMISSION.md](docs/CODEGEIST-SUBMISSION.md) for the complete inherited-vs-new breakdown.

## Who MyTurn is for

**People who stammer.** A developer can know exactly what is blocking a release and still lose their turn while trying to say it. MyTurn lets them prepare an update from a Jira issue, rehearse privately, and choose when to speak or post. They can use their own voice for part of a meeting and switch to a saved phrase or synthesized speech whenever they want. The goal is control over participation. MyTurn does not diagnose or treat stammering.

**People who sign or prefer text.** A teammate can type a reply or use a supported gesture, correct the draft privately, then share the words they approve. The Studio Audience window keeps signing footage and unfinished drafts off the shared display.

**Deaf and hard-of-hearing teammates who use lip-reading.** In the optional Studio, a speaking portrait adds visible mouth movements alongside audio and captions for the approved message. The animation can miss speech sounds, so keep captions visible and share important details such as issue keys in writing. This feature does not transcribe other speakers.

### A stand-up example

Before the meeting, prepare “The login fix is ready. I need a reviewer before release.” During the meeting, play the message when it is your turn. Afterward, review the destination issue and confirm the comment so the request stays with the work.

## Three Communication Modes

Type to Speak and Quick Communication support an optional metered Tavus video session. Sign to Speak can animate a personal portrait locally with LivePortrait. The private Studio preview shows the signing camera alongside the portrait. Share only the Audience window during a meeting.

| Mode | How it works |
| --- | --- |
| **Type to Speak** | Type or edit a private message, choose Piper Neural English (`english.onnx`, 22.05 kHz offline) or instant eSpeak fallback, adjust speed, preview on headphones, display captions, optionally generate MuseTalk 1.5 lip-sync on your own consented portrait, and copy/rehearse for Jira. |
| **Quick Communication** | Categorised workplace phrase board (Daily stand-up, Development, Blockers, Meetings, Code review, Testing, General, Personal favourites) with full add/edit/delete CRUD and multi-phrase drafting. |
| **Sign to Speak** | Sign privately using MyTurn gesture shortcuts (not ASL), teachable personal signs (DTW landmarks), or the isolated 250-word ASL classifier (GestureSign v2, MIT). The **Audience window** keeps you calmly at rest with natural blinking and never exposes signing hands, drafts, or confidence scores. Confirming speaks only your reviewed words with synchronized lips and captions. |

*Scope honesty:* Gesture shortcuts are custom meeting cues, not ASL. GestureSign v2 recognizes 250 isolated ASL words — it is not continuous ASL translation. No artificial hand gestures are ever generated.

## Atlassian Forge Jira Integration (`forge/`)

- **`jira:issuePanel` (`myturn-standup`)**: Accessible communication directly inside every Jira issue (Type & Speak, Quick Phrases, Stand-up Builder, Blocker Request, Private Sign Transfer, Accessibility settings, structured ADF v1 preview, two-step confirmation, duplicate-click lock, HTTP status error recovery).
- **`jira:issueAction` (`myturn-quick-update`)**: Modal quick-update action from the issue `•••` menu.
- **`jira:globalPage` (`myturn-dashboard`)**: Workspace stand-up dashboard backed by `POST /rest/api/3/search/jql` (`assignee = currentUser() AND statusCategory != Done ORDER BY updated DESC`) with `nextPageToken` pagination, blocker filters, phrase library, and accessibility controls.

All Jira requests use `@forge/bridge` with strict least-privilege scopes (`read:jira-work`, `write:jira-work`) and the logged-in user's own permissions. **Nothing is ever posted automatically.** Live deployment requires user authentication and `forge register` (see [forge/README.md](forge/README.md)).

## Quick Start (Windows, Local Studio + Jira Simulation)

1. Ensure **Node.js** is installed (`22 LTS` recommended for Forge CLI compatibility).
2. Double-click **`Start-Atlassian.cmd`** (checks dependencies, avoids duplicate instances via `/health`, detects optional `.lipsync` Python 3.14 or 3.11 MuseTalk runtimes, and opens `http://127.0.0.1:4189`).
3. Use `Ctrl+C` in the terminal window to stop cleanly (shuts down the persistent GPU worker too).
4. See [START-HERE.md](START-HERE.md) for the step-by-step walkthrough.

## Architecture & Security

See [docs/ARCHITECTURE-ATLASSIAN.md](docs/ARCHITECTURE-ATLASSIAN.md) for the full Mermaid architecture diagram, data-handling table, Forge/localhost security boundary, and third-party model attributions.

## Build & Verify

```powershell
# Build & test the Forge Custom UI bundle
npm run build --prefix forge
node forge/smoke.cjs
node forge/test-bridge.cjs

# Build the local Studio (hardlinks english.onnx without duplicating 63 MB)
npm run build --prefix studio

# Run automated Studio tests
node studio/test-motion.cjs     # Mouth timing, M/B/P closure, silence & seeking
node studio/test-presenter.cjs  # AI presenter mouth-only isolation, preview privacy & Stop
node studio/test-neural.cjs     # Mock MuseTalk single-photo & AI presenter playback
node studio/test.cjs            # Core camera, portrait, ASL 250, Audience privacy, preview caching
node studio/test-full.cjs       # Full regression + Piper neural voice + screenshots (supports MYTURN_PORT)
node studio/test-muse.cjs       # Cold vs warm MuseTalk 1.5 benchmark, caching, security & E2E
```

## Documentation

- [START-HERE.md](START-HERE.md) — First-run user guide
- [forge/README.md](forge/README.md) — Forge modules, manifest, and live deployment steps
- [docs/ARCHITECTURE-ATLASSIAN.md](docs/ARCHITECTURE-ATLASSIAN.md) — Diagram, privacy boundary, and licenses
- [docs/CODEGEIST-SUBMISSION.md](docs/CODEGEIST-SUBMISSION.md) — Verified Codegeist 2026 checklist, Devpost draft, video script, and change log
- [docs/README-AMAZON-LEGACY.md](docs/README-AMAZON-LEGACY.md) — Archived README of the earlier Amazon Hacks snapshot
- [ANTIGRAVITY-HANDOFF.md](ANTIGRAVITY-HANDOFF.md) — Full implementation, benchmark, screenshot, and verification handoff
