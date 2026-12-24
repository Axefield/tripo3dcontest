# Tripothon S1.5: Chapter Zero — Contest Agent Playbook

**A free, MIT-licensed toolkit built specifically for the Tripo AI Tripothon S1.5: Chapter Zero Game Jam (January 2027).** It translates this particular competition's rules and deliverables into actionable prompts, specialized agent skills, production milestones, and submission templates.

**[Register & submit on Tripo Studio](https://studio.tripo3d.ai/event/gamejam-2027)** · **[Read the organizer's rules on itch.io](https://itch.io/jam/tripo-game-jam-chapter-zero)** · [Master playbook](MASTER.md) · [Submission templates](templates/README.md)

## What is Tripothon Chapter Zero?

Tripo AI's Chapter Zero game jam challenges developers to create a short, compelling playable game or opening level using Tripo's AI-powered 3D tools. The aim is to demonstrate an experience players want to continue, rather than ship an entire finished commercial game.

- **Entry format:** solo or teams of 2–5; a new jam game or entirely new standalone level within an existing project, with prior work disclosed.
- **Experience:** organizers recommend approximately 3–5 minutes of playable content, with a 15-minute maximum.
- **Tracks:** Action & Adventure, Puzzle & Strategy, Casual & Simulation, and Story & Immersion.
- **Tripo requirement:** use Tripo Studio or its API in the actual project and document genuine usage. Other engines, tools and legitimately sourced assets are allowed.
- **Deliverables:** a playable build, real gameplay video, separate future-chapter trailer, development-post links, Tripo usage proof and game information.

The competition advertises cash awards, including a $10,000 global champion prize, and opportunities for further publishing and GDC showcase consideration; selection is not guaranteed.

| Event milestone | Published date and time |
|---|---|
| Submission opens | December 31, 2026, 16:00 UTC (January 1, 2027, UTC+8) |
| Submission closes | January 31, 2027, 15:59:59 UTC |
| Awards announced | March 15, 2027 |
| Assigned peer-review window | To be confirmed by the organizers |

## Official contest links

| Link | What to use it for |
|---|---|
| **[Tripo Studio: Chapter Zero event](https://studio.tripo3d.ai/event/gamejam-2027)** | Register, check official event details, and submit your final entry. |
| **[Tripothon S1.5 on itch.io](https://itch.io/jam/tripo-game-jam-chapter-zero)** | Public organizer rules, FAQ, tracks, prizes, and supplemental game jam participation. |
| **[Itch.io jam community](https://itch.io/jam/tripo-game-jam-chapter-zero/community)** | Participant discussion and project updates. |

**Tripo Studio is the authoritative submission destination.** An itch.io upload alone does not complete the official contest entry.

## Why this repository exists

The playbook is designed to help any Chapter Zero participant use an AI development agent as a structured collaborator. Rather than simply asking an agent to make a game, give it the competition-specific requirements and a defined role: eligibility, game design, implementation, Tripo asset integration, QA, devlog evidence, media preparation, release packaging, or assigned peer-review support.

It is deliberately independent of any specific game, engine, genre, programming language, or agent product. The documentation requires no installation, API key or paid credits. It helps participants make contest-compliant decisions while preserving existing systems, using their own authorized assets, and retaining verifiable evidence throughout development.

> **Unofficial community resource.** This repository is not affiliated with or endorsed by Tripo AI. It was created specifically for Tripothon S1.5: Chapter Zero, not the separate H3.5 Creator Challenge. The rules snapshot is dated December 24, 2026. Verify current rules, eligibility, upload limits and review obligations on the official organizer pages before entering.

## Quick start (under five minutes)

1. Clone or download this repository. In a terminal:

   ```sh
   git clone https://github.com/Axefield/tripo3dcontest.git
   cd tripo3dcontest
   ```

   No dependencies, API keys, plugin installation or credits are required to use the documentation. The kit is a collection of Markdown prompts, skills and copyable templates.

2. Read [MASTER.md](MASTER.md). Its requirements and main system prompt are the shared reference. [AGENTS.md](AGENTS.md) directs agents to the individual roles and skills.

3. Make a **private working copy** of [templates/](templates/README.md) in your game project or another local workspace. Record your actual starting point, current build, track, available assets and authorized generation budget. Do not put your unpublished entry, credentials, private screenshots or evidence into this public repository.

4. Start your agent with the following prompt. Replace the two placeholders with your actual local directories.

   ```text
   My game project: <project-directory>
   Contest playbook: <playbook-directory>

   Read the project's existing instructions and the playbook's
   MASTER.md and AGENTS.md. Apply the master system prompt and
   select only the role and skills relevant to the current phase.

   First verify current official requirements, inspect the actual
   project without changing it, and create a checklist of baseline,
   new standalone jam work, Tripo usage proof, build and submission.

   Confirm missing facts with me. Preserve working systems. Do not
   spend credits, publish or submit anything without my approval.
   For each step report actual evidence, blockers and next action.
   ```

5. Choose one playable loop, produce a clean candidate, then assemble and test the official entry packet. See the timeline below and [acceptance gates](MASTER.md#7-final-gono-go-gate).

### Using this kit with different agents

- **Coding agent with filesystem access:** open your game project and direct the agent to the playbook's absolute directory. Its existing repository instructions still apply. No need to copy over your own AGENTS.md.
- **Agent with no filesystem access:** paste the master prompt from Section 3 of MASTER.md, one role prompt from Section 4, and the relevant SKILL.md contents. Give it your actual project constraints.
- **Native skill system:** the eight skill folders contain portable SKILL.md definitions. They are not automatically installed globally. Follow your agent's documented skill installation procedure if you want native discovery; explicit reading works without installation.

Do not indiscriminately load every role and skill for every task. A solo developer can perform multiple roles with one agent; a team may distribute responsibilities.

## What's inside?

| File / folder | Use |
|---|---|
| [MASTER.md](MASTER.md) | Rules snapshot, timeline, master prompt, ten specialist role prompts, evidence schema, final go/no-go gate |
| [AGENTS.md](AGENTS.md) | Agent routing and common safeguards |
| [skills/](skills/) | Eight focused, separately invokable workflows |
| [templates/](templates/README.md) | Editable requirement ledger, entry information, baseline, asset provenance, playtest, media, devlog and receipt |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to report corrections and propose evidence-based improvements |
| [CHANGELOG.md](CHANGELOG.md) | Significant playbook and rules snapshot changes |

## Pick a role

| Prompt | Responsibility | Deliverable |
|---|---|---|
| P01 | Rules & eligibility | Verified requirements and compliance blockers |
| P02 | Creative direction | Track, playable loop, beat sheet and scope |
| P03 | Technical implementation | Incremental working build and test evidence |
| P04 | Tripo asset & provenance lead | Genuine Tripo assets, import checks and proof |
| P05 | UX & onboarding | Clear first-player journey and readability |
| P06 | QA & performance | Independent clean-build verification |
| P07 | Devlog & evidence | Source-backed devlog and reuse disclosures |
| P08 | Video & presentation | Gameplay recording, distinct future trailer and cover |
| P09 | Release & submission | Validated playable archive and entry packet |
| P10 | Peer review & results | Assigned review requirements and result verification |

Role prompts are in [MASTER.md §4](MASTER.md#4-specialized-system-prompts). Example requests:
- "Use P02 and tripothon-experience to design a complete short game loop."
- "Use P04 and tripothon-assets to inventory actual existing Tripo generations; budget zero new paid credits."
- "Use P06 to independently test the candidate from a clean extraction directory."
- "Use P09 to prepare the final packet. Stop for authorization before submission."

## Skills

| Skill | Load when |
|---|---|
| [tripothon-compliance](skills/tripothon-compliance/SKILL.md) | Checking rules, eligibility, deadline, single primary track and final compliance |
| [tripothon-experience](skills/tripothon-experience/SKILL.md) | Designing the core loop, pacing, onboarding and new standalone level |
| [tripothon-assets](skills/tripothon-assets/SKILL.md) | Selecting, importing, optimizing and documenting Tripo assets |
| [tripothon-qa](skills/tripothon-qa/SKILL.md) | Testing clean distribution builds, UX, accessibility and performance |
| [tripothon-evidence](skills/tripothon-evidence/SKILL.md) | Recording baseline, new work, real Tripo usage, AI/reuse, original devlog links |
| [tripothon-media](skills/tripothon-media/SKILL.md) | Preparing gameplay video, separate future trailer and cover/metadata |
| [tripothon-package](skills/tripothon-package/SKILL.md) | Making and validating web or desktop ZIP and entry packet |
| [tripothon-peer-review](skills/tripothon-peer-review/SKILL.md) | Verifying assigned review obligations and official results |

## Production sequence

These are **recommended** milestones, not organizer-mandated intermediate dates.

| Phase | Eastern dates | Exit condition |
|---|---|---|
| Prepare | Dec 24–30 | Baseline documented, asset inventory and test plan prepared |
| Core loop | Dec 31–Jan 7 | New game or standalone jam level playable start to finish |
| Polish | Jan 8–14 | Improve readability, feedback and performance; freeze scope |
| Verify | Jan 15–21 | Clean playable ZIP tested; gameplay capture and separate trailer ready |
| First submission | Jan 22–25 | All required fields, sources and files checked; authorized entry submitted |
| Revise | Jan 26–28 | Evidence-backed fixes and final update if needed |
| Buffer | Jan 29–30 | Critical fixes or confirmation only |
| Deadline | Jan 31, 10:59:59 a.m. ET | Confirm Tripo Studio received selected version |
| Post-jam | Review window not yet verified; awards Mar 15 | Complete assigned reviews and check official results |

The published submission window begins **Dec 31 at 11 a.m. Eastern** (Jan 1 in UTC+8) and closes **Jan 31 at 15:59:59 UTC**. Organizers recommend roughly 3–5 minutes of playable content; maximum 15 minutes.

## Final submission at a glance

Use [the requirement ledger](templates/compliance.csv) and [entry packet templates](templates/README.md), then verify official portal fields. This is a preflight list, not a substitute for Tripo's rules.

- New jam game or entirely new standalone level; honest baseline and reused-work declaration.
- One primary track and actual solo/team/captain details.
- Runnable HTML/Web ZIP preferred, or qualifying Windows/macOS ZIP plus download link, launch instructions and system requirements.
- Actual gameplay video for public viewing (no more than 100 MB).
- **Separate** 30–90 second future-chapter trailer, clearly distinguishing present gameplay from future concepts.
- Title, cover, concept, core mechanics and target players.
- Original social devlog links with real development stages and iterations.
- Authentic Tripo Studio or API usage evidence; AI, third-party and pre-existing work disclosed.
- Optional roadmap.
- Accurate official receipt after authorized submission; assigned peer reviews later.

**Submit through Tripo Studio.** Itch.io is a supplemental channel. Do not label an old completed game as new or pretend a generated model is used if it does not enter the playable build. If the exact eligibility of an older prototype or pre-jam Tripo asset is unclear, record the ambiguity instead of guessing.

## Budget, privacy and release discipline

The documentation itself is free to run and uses no Tripo credits. Set your own authorized generation budget; start with existing assets where permitted and obtain permission before billable calls. Do not expose API secrets, private files or unrelated personal information in proof. Use a private project workspace and make only intentional public posts.

The agent should give a per-task checkpoint: goal, changed files, measured evidence, status, blockers and next action. A source-only inspection is not a successful game build. No publishing, actual entry, review submission or organizer outreach without the entrant's approval.

## Participate and keep it accurate

Please report outdated rule interpretations or proposed improvements with official sources. See [CONTRIBUTING.md](CONTRIBUTING.md). For contest questions, use Tripo's [official event page](https://studio.tripo3d.ai/event/gamejam-2027), its [rules and FAQ](https://itch.io/jam/tripo-game-jam-chapter-zero), and [community](https://itch.io/jam/tripo-game-jam-chapter-zero/community).

## License

This playbook is released under the [MIT License](LICENSE). You are welcome to use, adapt and redistribute it, including for commercial projects, subject to the license terms. Tripo branding, third-party assets and external contest rules are not covered by this repository license.
