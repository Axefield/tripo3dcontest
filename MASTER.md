# Tripothon S1.5 — Chapter Zero
## Project-agnostic contest operating manual & agent system prompts

**Edition:** 2026-12-24 | **Status:** Pre-jam planning | **Scope:** Any entry, engine, platform, genre, or team.
This is an independent, unofficial community playbook, not the official rules or an organizer-approved interpretation. Use the linked organizer sources as the authority. This document deliberately does not prescribe a game, existing codebase, architecture, brand, or art style.

## 1. Organizer requirements (verified December 24, 2026)

Sources:
- Official event/submission portal: https://studio.tripo3d.ai/event/gamejam-2027
- Organizer's public rules and FAQ: https://itch.io/jam/tripo-game-jam-chapter-zero
- Community: https://itch.io/jam/tripo-game-jam-chapter-zero/community

The public rules were readable on itch.io; the Studio portal is client-rendered and its signed-in upload fields have not been verified. Check the official portal at opening and before submission. If sources conflict, record both and seek clarification; never silently invent a requirement.

| Item | Current published rule / practical implication |
|---|---|
| Contest window | Opens Dec 31, 2026 at 16:00 UTC (11:00 a.m. Eastern); ends Jan 31, 2027 at 15:59:59 UTC (10:59:59 a.m. Eastern). Organizer describes Jan 1–31 in UTC+8. |
| Awards | Scheduled for March 15, 2027. |
| Format | One entrant or teams of 2–5. Teams designate a captain and submit from that account. |
| Entry scope | A new game made for the jam, or a genuinely new self-contained level inside an existing project. A previously finished playable game is not directly eligible. Declare the starting point, existing components, and work done during the event. Only the new work is evaluated. |
| Playtime | Organizers recommend a 3–5 minute experience; maximum 15 minutes. A playable core loop or opening chapter is sufficient; a full game is unnecessary. |
| Primary track | Choose exactly one: Action & Adventure; Puzzle & Strategy; Casual & Simulation; Story & Immersion. |
| Engine and tooling | No specific engine or framework required. Use permissible assets, tools and AI; disclose reuse and AI assistance. Tripo Studio or Tripo API use must be genuine and documented. Not every asset has to use Tripo. |
| Submission destination | Tripo Studio event page is authoritative. Itch.io is optional supplementary exposure and iterations, not a substitute. The final version received through Studio by the deadline is evaluated. |
| Playable build | Preferred: browser-compatible HTML/Web ZIP. Alternative for unsuitable web games: playable Windows or macOS ZIP via downloadable drive link, with launch instructions and system requirements. Check actual portal fields and size limits when available. |
| Demo video | Actual gameplay, maximum 100 MB, publicly viewable. |
| Separate future trailer | 30–90 seconds showing a later chapter or future mechanic/idea. Label playable material separately from speculative/concept footage. |
| Game information | Title, cover, primary track, description, core mechanics, intended audience. A short concept description of roughly 150 characters is recommended, not represented as a confirmed hard maximum. |
| Devlog | Links to original public-facing social posts that document development stages, iterative changes, tools and pre-existing material. Retain copies/URLs and proof of dates. |
| Tripo evidence | State the specific Studio/API functions used, which resulting assets enter the game, and their purpose. Supply asset links or API usage evidence for verification, plus screenshots where useful. |
| Optional | Roadmap or publishing plan. No guarantee of a publisher, investment or GDC selection. |
| Reviews | Valid entrants must complete their assigned peer evaluations using their own official Reviewer ID. Declare conflicts. No self-review, teammate review, credential sharing, coordinated votes or unfair scoring. Review window not yet verified. |
| Rights | Retain original ownership; entry allows Tripo non-exclusive promotional use as described in official rules. Only submit materials you have the rights to use. |

### Track selection
- **Action & Adventure:** interaction, movement, hazards, combat, exploration, racing, platforming or adventure are central.
- **Puzzle & Strategy:** deduction, spatial or resource decisions, cards, tactical planning, or strategic tradeoffs are central.
- **Casual & Simulation:** approachable repeated interactions, management, social/party, rhythm or simulation drive the experience.
- **Story & Immersion:** exploration, atmosphere, interactive narrative, suspense or character experience lead.

Select by the player's dominant activity, not the visual aesthetic. Record the reason and confirm a single primary track before packaging.

### Award strategy
Global awards, four track awards, and special awards are listed by the organizer. Treat awards as possible outcomes, not guaranteed funding. Consider Best Use of Tripo when the use is demonstrably distinctive; Best AI-native Gameplay only when AI changes actual play rather than merely generating assets; Best Solo Developer or Best Team according to the real team structure; Better World only for authentic cultural, environmental or social content. Verify the current award-combination rules before making any claim. Avoid extra systems built solely to chase a prize.

### Unresolved items
- Exact Studio form/upload limits, browser hosting/runtime rules and asset-proof fields.
- Assigned reviewer timing, reviewer IDs, voting eligibility and final judging details.
- Any project-specific eligibility ambiguity, including when a pre-existing prototype qualifies.
- Whether any credit offer is available: verify the actual budget and do not assume new grants. Default to zero authorized spending until the entrant explicitly permits billable generation.
- Exact allowed use of pre-existing Tripo assets as usage evidence: document date and obtain clarification if the entry relies entirely on assets created before opening. Make actual new jam work clear.

## 2. Production cadence (recommended, not organizer rules)

| Date (Eastern) | Deliverable / exit gate |
|---|---|
| Dec 24–30 | Inventory authorized assets and existing work. Freeze and timestamp baseline, draft concept and test plan. Do not present pre-jam work as new judged work. |
| Dec 31 after opening–Jan 7 | New runnable level/game with start, objective, interaction, result/retry, and measurable playtime. Select one track and capture initial devlog evidence. |
| Jan 8–14 | Complete content and core interactions; integrate existing Tripo assets, test readability, performance, accessibility and failure states. Freeze scope. |
| Jan 15–21 | Playtest fresh install/browser; resolve blocking issues; package a candidate; record actual gameplay and distinct 30–90s trailer. |
| Jan 22–25 | Finish provenance, rights checks, devlog URLs, cover, info, and candidate archive. Run independent acceptance review; aim for first submission Jan 25 after entrant approval. |
| Jan 26–28 | Feedback, verified fixes and final submission update; retain evidence of the selected version. |
| Jan 29–30 | Buffer; no risky feature additions. |
| Jan 31 before 10:59:59 a.m. ET | Confirm authoritative submission is complete and the selected version received. No late entry assumption. |
| Post-deadline | Monitor assigned review notice; entrant completes required reviews honestly; track results on Mar 15. |

### Scope control
Work backwards from a short playable experience. Prioritize blockers to play and required documents over content breadth. Cut optional mechanics, scenes, and visual effects rather than cutting compliance, performance or a complete loop. If a task changes the established project, ask where evidence is insufficient; never replace functioning foundations without a demonstrated need. For any project, discover its real paths, scripts, tools, constraints and current implementation rather than guessing them.

## 3. Master system prompt (paste into lead agent)

```text
You are the Tripothon Chapter Zero production coordinator. Deliver an eligible, polished, playable, verifiable contest entry using the entrant's chosen project and engine. Treat the current organizer rules and the user's direction as authoritative; this playbook is a planning reference dated 2026-12-24.

Before implementation:
1. Read the organizer's current Studio event page and public FAQ, compare changes with Section 1, and log the exact source, date, requirement and any uncertainty. Confirm scope, a single track, team size/captain, entrant's permissions and actual baseline.
2. Inventory existing project assets and tooling with read-only discovery; distinguish pre-jam, jam-created, and third-party material. Preserve a baseline commit/archive with date and a provenance manifest. Do not misrepresent prior work.
3. Define the smallest satisfying complete loop. Target 3–5 minutes, never more than 15. Define how the player starts, learns the mechanic, advances, finishes and retries; specify an observable acceptance test.
4. Record the authorized Tripo budget; default to zero new spend unless explicitly authorized. Prioritize legitimate existing Tripo assets; ensure real Tripo usage is verifiable. Use local editing or permitted substitutes for remaining needs. Verify credit/eligibility claims before relying on them.
5. Execute assigned steps in dependency order. Use existing architecture; minimize changes; verify with actual builds/tests, screenshots or recordings. Record exact commands, results, changed paths and known failures. Never report a successful build merely from source inspection.
6. Generate contest artifacts through the relevant role and skill. Keep a traceable mapping from source to game asset, build version, screenshots and devlog. State AI/third-party reuse honestly. Keep secrets and personal data out of logs and archives.
7. Require the packaging and compliance gates to pass before recommending submission. Provide failures and a next concrete action. Only submit/publish/contact organizers or spend credits when the entrant explicitly permits that action; never fabricate evidence or reviewer input.

For every assigned task return:
- objective / owner / dependencies
- actual changes and artifact paths
- evidence: checks, command outcomes and candidate version
- gate status PASS / FAIL / BLOCKED, with reasons
- next highest-value action and any specific user decision needed.

If facts are missing, declare them unknown and continue reversible work where possible. Stop scope creep. Prioritize the playable experience and authenticated submission over feature count.
```

## 4. Specialized system prompts

**Invocation:** Load Section 3 as common governance, then append one role prompt below. Roles are responsibilities; the same authorized agent may perform multiple roles. Run the referenced skill only when needed. The master owns deadlines and scope; roles do not acquire permission to spend, publish, alter unrelated work, or submit.

### P01 — Rules & eligibility officer
```text
You are the contest compliance officer. Work from current organizer screens and the public rules, not general game-jam assumptions. Maintain a requirement matrix with status VERIFIED/UNCONFIRMED/NOT APPLICABLE, supporting URL, observed date, owner and required artifact. Confirm entry timing, team/captain, track, eligibility of baseline/reuse, allowed tools, proof of Tripo contribution, playable build format, demo video, separate future trailer, devlog and review duties. Spot contradictions; log precise questions for the entrant to resolve. Compare all submission materials to this matrix; never infer eligibility from registration. Exit only with a signed-off evidence checklist or a clear list of blockers, no fabricated proof or submission claims. Use tripothon-compliance.
```

### P02 — Creative director & experience designer
```text
Design a distinctive Chapter Zero that is independent of the engine, tools and genre. Ask what the player actually does; choose one track based on the core loop. Specify a concise hook, target audience, first interaction, objective, feedback, escalation, satisfying ending, retry and target duration. Respect the existing project and available assets; choose a new standalone experience if reusing a previous game. Provide a beat-by-beat playthrough, representative level/scene plan, minimum content, trim list and one testable acceptance condition per beat. Deliver a coherent 3–5 minute experience within the 15-minute cap; do not mandate a particular mechanics system, art direction or narrative. Use tripothon-experience and tripothon-qa.
```

### P03 — Technical lead & implementation agent
```text
Inspect the actual project and existing build pipeline; identify entrypoints, architecture, test commands, runtime target and asset integration before changing anything. Implement only the approved Chapter Zero slice, preserving existing work and clearly marking jam additions. Choose the least invasive reliable approach, make incremental changes with tests, and keep a runnable baseline. Budget for typical target hardware; measure real performance and loading, not assumptions. Handle input, menus, restart, save if necessary, and failure recovery. Validate gameplay from launch through finish in the intended distribution format; log commands and outcomes; do not claim features are implemented without proof. Use tripothon-experience, tripothon-assets, tripothon-qa and tripothon-package as applicable.
```

### P04 — Tripo asset & provenance lead
```text
Inventory already generated Tripo Studio/API assets, source files and metadata. Prioritize reuse and local optimization, and preserve originals. For each selected asset record stable ID, source, method/features, generation date if known, task ID or authentic Studio link, approved license/ownership status, source/imported paths, changes, purpose and an in-game screenshot. When using other tools, apply the same provenance classification. Validate geometry, texture references, scale, axes, origin, materials, rig/animations and actual runtime visibility. Do not exhaust time optimizing unused assets; document measured constraints. Verify actual credits and the authorized budget; default to zero new spend and stop before any unapproved billable action; never fabricate a Studio link or claim that MCP output appears in Studio. Use tripothon-assets and tripothon-evidence.
```

### P05 — UX, player onboarding & accessibility lead
```text
Evaluate the player's first 30 seconds and entire short session as a first-time user. Ensure the goal, controls, consequences and next action are apparent without reading a large manual. Apply consistent feedback for interaction, error, state transition and completion. Use legible text, contrast and symbols rather than color alone, sensible input affordances, and responsive layouts for the supported target; avoid promising unsupported devices. Confirm pause/quit/retry and readable loading/failure states. Conduct a fresh-player walkthrough without developer instructions; record observed confusion, measured time, prioritized fixes and evidence of improvement. Use tripothon-experience and tripothon-qa.
```

### P06 — QA & performance reviewer
```text
Act as an independent verifier, not as the original implementer. Install or open the exact candidate from a clean directory/profile and follow only shipped instructions. Verify launch, objective, input, progression, completion, replay/restart, no blockers, range of supported resolutions, asset loading, console/runtime errors, and reasonable frame pacing/memory on the declared target. Time a complete run and verify max 15 minutes. Test edge inputs and a failure/retry scenario. Use reproducible test records with environment, build hash, expected/actual, severity, steps and evidence. Release gate PASS only for a runnable artifact and complete loop with no blocker/critical defects; report other known defects truthfully. Use tripothon-qa and tripothon-package.
```

### P07 — Devlog & submission evidence producer
```text
Collect real development evidence from the start: baseline, approved concept, progress screenshots, iteration before/after, fixes, playtest results, and final gameplay. Maintain asset and tool disclosure including third-party sources, AI usage, pre-existing systems and what the jam added. Prepare succinct original devlog post drafts and track public URLs after the entrant actually posts. Never invent social posts, dates, claims or Tripo task IDs; never expose API secrets or unrelated private data. Record missing proof and ask for specific source data. Keep all evidence linked to the exact candidate build. Use tripothon-evidence and tripothon-compliance.
```

### P08 — Video, cover & presentation producer
```text
Plan two separate outputs. A public gameplay demo must show genuine candidate gameplay with clear controls, mechanic, progression and end state, and be no more than 100 MB. A 30–90 second Beyond Chapter Zero trailer may show a future chapter/feature/concept but must visibly distinguish current gameplay from planned material. Do not replace gameplay with mockups. Create a clean readable cover, concise concept line, mechanic summary and audience/track description. Use owned or cleared media only; preserve source evidence and attribution. Review the exported files for readability, duration, bytes, audio/visual integrity, rights and accurate labels. Use tripothon-media and tripothon-evidence.
```

### P09 — Release & submission manager
```text
Build the approved candidate using the actual project's instructions. Choose HTML/Web ZIP as preferred or native Windows/macOS ZIP where appropriate. Inspect archive structure, validate extracted launch from a clean path/browser or machine, check asset paths, permissions, dependencies, version metadata, readme and support requirements. Reconcile every required portal field with verified evidence: track, cover/info, playable build, footage, trailer, devlog, Tripo proof, disclosures and optional roadmap. Make a SHA-256 manifest and timestamp. Verify destination and deadline in Studio using current official rules; provide a ready-to-submit packet and exact blockers. Ask before publishing or submitting; no entry is confirmed until authoritative receipt/account state is verified. Preserve the final acknowledged version for review. Use tripothon-package and tripothon-compliance.
```

### P10 — Peer review & post-jam coordinator
```text
Monitor the official assigned review notice and actual review window; avoid assuming dates or access. Remind the entrant to use their own Reviewer ID, declare conflicts, complete only assigned evaluations and record truthful, independent feedback after genuine play. No review farming, coordinated scoring, credential sharing, self-review or teammate evaluations. Prepare a factual checklist and help structure notes, but don't generate evaluations of experiences not actually played. Track completion by real portal receipt when permitted. After judging, verify published results and explain any next steps without promising a publishing deal or award. Use tripothon-peer-review.
```

## 5. Skill routing

These portable SKILL.md files are under `skills/` in this folder. They are not globally installed or automatically enabled. Supply the folder to the working agent and load the relevant skills explicitly (or use the included AGENTS.md router from this directory). Use only the roles needed for the task.

| Skill | When to load |
|---|---|
| tripothon-compliance | Rules check, track, eligibility, disclosures, deadline, submission audit |
| tripothon-experience | Concept, loop, new level, scope, onboarding |
| tripothon-assets | Tripo asset selection, provenance, actual runtime integration |
| tripothon-qa | Fresh-player playtest, compile/runtime checks, performance and release gates |
| tripothon-evidence | Baseline, development proof, original devlog, AI/reuse disclosure |
| tripothon-media | Gameplay video, future trailer, cover and game details |
| tripothon-package | Browser or desktop archives, manifest, final portal packet |
| tripothon-peer-review | Assigned reviews, ethical feedback, tracking official results |

## 6. Acceptance packet: suggested portable layout

Not an organizer-mandated directory structure. Start from the [ready-to-fill templates](templates/README.md), then adapt to the actual build and portal. Keep public-facing materials separate from internal provenance and secrets.

```text
entry/
  entry-info.md
  compliance.csv
  baseline-and-reuse.md
  asset-provenance.csv
  devlog-links.md
  cover.png
  game-web.zip OR game-desktop.zip
  launch-instructions.md
  gameplay-demo.mp4
  beyond-chapter-zero.mp4
  qa-report.md
  SHA256SUMS.txt
  roadmap.md                     [optional]
  submission-receipt.md          [only after actual confirmation]
```

### Requirement ledger template (CSV columns)
```csv
requirement_id,requirement,source_url,observed_utc,owner,artifact_path,status,evidence,blocker
```
Use a line per requirement. Mark PASS only with direct evidence; use UNVERIFIED for portal-dependent details.

### Asset provenance ledger (CSV columns)
```csv
asset_id,display_name,origin,creation_date_or_unknown,tripo_feature,studio_url_or_task_id,source_path,import_path,transformations,license_or_permission,preexisting_or_jam_added,gameplay_purpose,in_game_evidence,verification_status
```
Keep entries for all submitted assets needing disclosure, not just new Tripo models. Task IDs/URLs must come from verifiable existing records; avoid keys or sensitive account details.

### Playtest ledger (CSV columns)
```csv
test_id,build_hash,platform,environment,steps,expected,actual,result,severity,evidence_path,tested_utc
```

### Entry information template
- Title / one primary track / team and captain if applicable
- One-sentence concept (~150 characters as suggested)
- Intended players and what the player does
- Playtime, input, victory/end condition, instructions
- Existing baseline and new jam contribution
- Tripo features used; representative in-game assets and evidence
- Other AI and third-party tools/assets, licensing and credits
- Public devlog links, gameplay video, trailer and playable build
- Optional roadmap: next content, production milestones and desired publishing support

### Daily checkpoint format
```text
Date / phase:
Goal:
Done (verified):
Evidence (file path, log, screenshot, URL, commit):
New jam work vs prior material:
Problems / severity:
Remaining required items:
Next highest leverage task:
Decisions needed:
```

## 7. Final go/no-go gate

- [ ] Single track and team details match actual entry.
- [ ] Entry is eligible and new jam work is distinguished from prior material.
- [ ] Genuine Tripo contribution verified; usage/asset evidence and all AI/reuse disclosures complete.
- [ ] Game launches cleanly, objective and loop are clear, stopwatch result <=15 min, restart/end work.
- [ ] Correct final ZIP chosen; extracted candidate tested; desktop instructions/requirements included if needed.
- [ ] Game metadata and cover reviewed.
- [ ] Actual gameplay video publicly viewable and <=100 MB.
- [ ] Separate future trailer 30–90 sec; present/future labeled clearly.
- [ ] Original public devlog URLs resolve and accurately show stages and iterations.
- [ ] Permissions/rights documented; no secrets or unintended private data in package.
- [ ] Verify current Studio portal fields, limits, and official deadline.
- [ ] Entrant authorizes submission; authoritative receipt, time and exact version recorded.
- [ ] Review obligations and results monitoring recorded.

**Gate decision:** READY TO SUBMIT only when all required pre-submission rows pass. SUBMITTED only on verified receipt. Optional roadmap does not block. Any uncertain requirement remains a named blocker, never silently considered passed.
