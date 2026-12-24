# Tripothon Chapter Zero — Agent Playbook

A reusable set of system prompts, workflows and contest-specific skills for **Tripothon S1.5: Chapter Zero**. It helps developers and coding agents make an eligible, playable entry and prepare submission evidence, no matter which game, genre, engine or development stack they use.

This is not a game template or an engine. It is a contest operations layer that can be used with an existing project or a new one. It does not modify your game, install plugins, generate models, spend credits or publish anything by itself.

## Start here

1. Read [MASTER.md](MASTER.md), especially the official requirements (Section 1), schedule (Section 2), master system prompt (Section 3), and role prompts (Section 4).
2. Give your development agent the master prompt and the role it needs for the current task. The agent can also read [AGENTS.md](AGENTS.md), which directs it to the appropriate skill.
3. Tell the agent which project to work on, its current state, whether you are using a new game or a new standalone level, and any restrictions on time, spending and publishing.
4. Work through the stages below. Require a runnable build and real evidence at each milestone, then prepare the official submission packet.

> **Important:** The organizer's rules take precedence over this playbook. Check [the official Tripo Studio event](https://studio.tripo3d.ai/event/gamejam-2027) and [organizer's itch.io rules and FAQ](https://itch.io/jam/tripo-game-jam-chapter-zero) before beginning the jam and before submitting. This playbook's requirements snapshot is dated December 24, 2026.

## How to use it with coding agents

### Option A — Open this folder in your agent

From PowerShell:

```powershell
Set-Location (Join-Path $HOME 'tripo3dcontest')
Get-ChildItem -Name
```

Open this folder as a working directory in your agent's interface. Start with this prompt:

```text
Read README.md, MASTER.md and AGENTS.md in this folder. Act as
the contest coordinator. Review the current official requirements,
ask for missing project-specific details only when necessary,
and create a prioritized Chapter Zero plan. Use the relevant skills
as needed. Do not modify a game until I have identified the project.
Do not spend credits or submit/publish anything without authorization.
```

### Option B — Work directly inside your game project

Keep the contest folder separate from your codebase. Open the actual game project in your coding agent and provide this instruction:

```text
Use <absolute-path-to-tripo3dcontest>\MASTER.md and AGENTS.md as
the contest reference. Read the actual project's instructions and
inspect its existing architecture and current build first.
Select the relevant contest role and skills; work within the
project rather than duplicating or replacing its existing systems.
Record new jam work, pre-existing content and evidence separately.
```

Replace the project-specific details in the following examples with your real project and current goal:

- **Design:** "Use the Creative Director role (P02) and tripothon-experience. Define one complete opening experience that fits the rules."
- **Assets:** "Use the Tripo Asset Lead role (P04) and tripothon-assets. Inventory my existing models, validate imports, and prepare actual usage evidence. Budget: zero new paid credits."
- **Implementation:** "Use the Technical Lead role (P03). Implement the approved standalone level inside the named project, preserving the existing architecture and reporting test results."
- **Testing:** "Use the QA Reviewer role (P06), create a clean candidate and test its complete playable loop. Give me reproducible blockers."
- **Release:** "Use the Release Manager role (P09). Prepare a complete, validated submission packet. Stop before submitting it."

### Option C — Use only the prompts or a skill

For any agent that cannot read local files, paste the master prompt from Section 3 of MASTER.md, then paste the relevant role prompt from Section 4 and the selected SKILL.md body. Provide actual project paths and requirements separately as needed.

The eight skills in this folder are portable Markdown skill definitions with their own frontmatter. They can be read explicitly even if your agent does not automatically discover this directory. To install them into an agent's native skill system, follow that agent's documented installation workflow; this package intentionally does not change your global configuration. Do not simply concatenate all eight skill files into every task. Load only the ones that apply.

## What each file does

```text
tripo3dcontest/
  README.md                  This getting-started guide
  MASTER.md                  Rules, master prompt, roles, schedule, templates
  AGENTS.md                  Agent routing instructions
  skills/
    tripothon-compliance/    SKILL.md
    tripothon-experience/    SKILL.md
    tripothon-assets/        SKILL.md
    tripothon-qa/            SKILL.md
    tripothon-evidence/      SKILL.md
    tripothon-media/         SKILL.md
    tripothon-package/       SKILL.md
    tripothon-peer-review/   SKILL.md
```

### Agent roles

These are responsibilities, not ten agents that must all run simultaneously. A solo developer can reuse one agent and switch roles; a team can assign different people or agents where it helps.

| Prompt | Responsibility | Output |
|---|---|---|
| P01 | Rules and eligibility | Requirements ledger and eligibility blockers |
| P02 | Creative direction | Core loop, beat sheet, scope and track |
| P03 | Technical implementation | Working candidate and verified tests |
| P04 | Tripo assets and provenance | Imported assets, proof and provenance ledger |
| P05 | UX and onboarding | Clear first-player experience and usability findings |
| P06 | QA and performance | Independent playtest, defects and acceptance evidence |
| P07 | Devlog and evidence | Baseline, original development posts and disclosures |
| P08 | Video and presentation | Gameplay video, separate future trailer, cover/info |
| P09 | Release and submission | Clean tested archive and complete entry packet |
| P10 | Peer review and results | Honest assigned-review checklist and results tracking |

### Reusable skills

| Skill | Use it when |
|---|---|
| [tripothon-compliance](skills/tripothon-compliance/SKILL.md) | Checking rules, eligibility, track, deadlines or final compliance |
| [tripothon-experience](skills/tripothon-experience/SKILL.md) | Designing the core gameplay loop, onboarding or a standalone level |
| [tripothon-assets](skills/tripothon-assets/SKILL.md) | Selecting, importing, optimizing and documenting actual Tripo assets |
| [tripothon-qa](skills/tripothon-qa/SKILL.md) | Verifying a clean build, player experience, performance or regression |
| [tripothon-evidence](skills/tripothon-evidence/SKILL.md) | Recording baseline, changes, original devlog links and disclosure |
| [tripothon-media](skills/tripothon-media/SKILL.md) | Preparing actual gameplay video, separate future trailer and cover |
| [tripothon-package](skills/tripothon-package/SKILL.md) | Building and verifying the official entry packet |
| [tripothon-peer-review](skills/tripothon-peer-review/SKILL.md) | Checking assigned peer-review duties and official results |

## Recommended production sequence

| Phase | Target | Completion gate |
|---|---|---|
| Pre-jam preparation | Dec 24–30 | Existing assets inventoried, baseline dated, concept and intended track planned. |
| Opening / core loop | Dec 31–Jan 7 | A new runnable complete experience with a clear start, interaction, objective, ending and restart. |
| Content and polish | Jan 8–14 | Core content integrated; scope frozen; UX and asset performance checks. |
| Verification / media | Jan 15–21 | Clean build tested, actual gameplay recorded, distinct future trailer ready. |
| First entry | Jan 22–25 | Evidence, disclosures, cover, metadata and all required files verified; entrant submits through Studio. |
| Revisions | Jan 26–28 | Fix acceptance issues and verify updated candidate. |
| Buffer | Jan 29–30 | Final confirmation and critical fixes only. |
| Official deadline | Jan 31, 10:59:59 a.m. Eastern | Confirm the authoritative submission was received. |
| Post-jam | Review window TBD; results Mar 15 | Complete assigned reviews honestly and monitor announced results. |

The work dates are recommendations, not organizer-mandated intermediate deadlines. Official submission begins Dec 31 at 11:00 a.m. Eastern (Jan 1 in UTC+8).

## Every project should answer these questions

- What can the player actually do, and what makes the opening worth continuing?
- Which single primary contest track matches that loop?
- Is the entry a new game for the jam or an entirely new standalone level in an existing project?
- What is pre-existing, what is genuinely new jam work, and how do we prove it?
- What Tripo assets or features are used in the actual playable build? What proof exists?
- Can a judge extract the archive and play the complete experience without developer instructions?
- Are all submitted assets, music, footage and third-party materials authorized and disclosed?
- Are the official entry requirements complete, with no false claims or unverified links?

Prefer the recommended 3–5 minute loop. A complete run must not exceed 15 minutes. The contest does not require a full-length game.

## What the final packet contains

Use the templates and go/no-go gate in MASTER.md Sections 6–7. The organizer's current requirements control the real upload fields.

- Playable HTML/Web ZIP (preferred) or supported Windows/macOS ZIP with accessible download link and instructions.
- Actual gameplay footage, publicly viewable and within the 100 MB limit.
- Separate 30–90 second Beyond Chapter Zero trailer, clearly distinguishing current gameplay from future concepts.
- Game title, cover, single track, concept description, mechanic and intended players.
- Original social devlog links showing stages and meaningful iteration.
- Genuine Tripo use evidence, asset provenance, AI/third-party disclosures and existing-vs-jam contribution.
- QA log and exact final build version; archive hashes are recommended internally.
- Optional roadmap or publishing plan.
- Official submission receipt, once actually received.

**Do not submit a finished older game as new.** Use a new entry or new standalone level, and disclose prior frameworks/assets honestly. The Studio entry is the official submission; itch.io is supplemental. Keep a record of the portal's current upload limits, rules and reviewer deadlines instead of guessing them.

## Reporting and safeguards

Give each agent task a concrete objective, permitted files, target outcome, evidence and exit gate. Request brief checkpoints with changed paths, test results, verified progress, blockers and next action. Require missing rules, proof or license information to be marked unverified.

The current default is no additional paid Tripo generation. Use existing assets, locally optimize them, and document the contribution. Any new paid API call requires explicit budget approval. Never expose API keys in evidence, logs, or the ZIP. Do not invent links, task IDs, review scores or submission receipts. The entrant remains in control of publishing, submitting, spending, organizer outreach and assigned peer reviews.

## Official resources

- [Tripo Studio — official event and submission](https://studio.tripo3d.ai/event/gamejam-2027)
- [Tripothon S1.5 — organizer rules and FAQ](https://itch.io/jam/tripo-game-jam-chapter-zero)
- [Itch.io community](https://itch.io/jam/tripo-game-jam-chapter-zero/community)

For future contest revisions, update the dated requirements in MASTER.md first, then update only affected skills and this guide if the workflow changes.
