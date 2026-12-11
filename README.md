<div align="center">

# K E E P I T H A N D Y

### I N D E P E N D E N T &nbsp; / &nbsp; S O F T W A R E &nbsp; / &nbsp; R E S E A R C H &nbsp; / &nbsp; G A M E S

**Building small coding models from scratch, immersive games, deterministic systems, and developer infrastructure.**

[![GitHub](https://img.shields.io/badge/GITHUB-KEEPITHANDY-181717?style=for-the-badge&logo=github)](https://github.com/keepithandy)
[![Plex](https://img.shields.io/badge/RESEARCH-PLEX-7257a5?style=for-the-badge)](https://github.com/keepithandy/plex-nano)
[![Ashfall](https://img.shields.io/badge/GAME-ASHFALL-805646?style=for-the-badge)](https://github.com/keepithandy/Ashfall)
[![Northline](https://img.shields.io/badge/STUDIO-NORTHLINE-313b36?style=for-the-badge&logo=itchdotio)](https://northline-studio.itch.io/)

![Research](https://img.shields.io/badge/WEIGHTS-SCRATCH_TRAINED-18786c?style=flat-square)
![Engineering](https://img.shields.io/badge/ENGINEERING-EVIDENCE_FIRST-3567a5?style=flat-square)
![Systems](https://img.shields.io/badge/SYSTEMS-LOCAL_FIRST-7257a5?style=flat-square)
![Snapshot](https://img.shields.io/badge/PORTFOLIO-DEC_10_2026-53617a?style=flat-square)

**[Research](#research) · [Game development](#games) · [Systems & tooling](#systems) · [Progress dashboard](#progress) · [Evidence library](#evidence) · [Technology](#technology)**

</div>

---

> [!NOTE]
> **Development record / December 10, 2026.** This profile brings together public project documentation, repository heads, release records and research evidence. Implemented, published, experimentally measured and planned work are deliberately distinguished. A source commit is not a release, a passing test is not a field-performance guarantee, and a research result is not a claim of general intelligence.

## 01 / Mission control

<table>
<tr>
<td width="50%" valign="top">
<h3>🧬 Research laboratory</h3>
<strong>Plex</strong> — two separately initialized coding-model lines, local inference and verified code editing. The current 600M research program investigates source conditioning and premature end-of-sequence behavior, not parameter-count scaling.
<br><br><a href="https://github.com/keepithandy/plex-nano">Explore the research repository →</a>
</td>
<td width="50%" valign="top">
<h3>🌒 Game production</h3>
<strong>Ashfall</strong> — a PC-first, first-person extraction horror game in Godot. Building a believable rural settlement, meaningful expedition routes, physical interaction and persistent progression.
<br><br><a href="https://github.com/keepithandy/Ashfall">Explore Ashfall →</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>⚙️ Simulation engineering</h3>
<strong>Pulse Engine</strong> and <strong>Outpost Zero</strong> — deterministic simulation contracts and playable, local-first strategy systems.
<br><br><a href="https://github.com/keepithandy/pulse-engine">Engine →</a> · <a href="https://github.com/keepithandy/outpost-zero">Game →</a>
</td>
<td width="50%" valign="top">
<h3>🛠️ Developer foundations</h3>
<strong>Merge Guard</strong> and <strong>Stackquay</strong> — practical review tooling and self-hosted application infrastructure with explicit operational boundaries.
<br><br><a href="https://github.com/keepithandy/merge-guard">Review tooling →</a> · <a href="https://github.com/keepithandy/stackquay">Infrastructure →</a>
</td>
</tr>
</table>

<div align="center">

| **7** | **2** | **600,372,480** | **1.1.0** |
| :---: | :---: | :---: | :---: |
| Public project repos reviewed* | Scratch-initialized Plex model lines | Plex 600M parameters | Last Stop Motel source release |

<sub>*Excludes this profile repository; count is the connected public project inventory reviewed on December 10, not a lifetime project count.</sub>

</div>

### Portfolio directory

| Project | Domain | Documented stage | Start here |
| :--- | :--- | :--- | :--- |
| **Plex** | Local coding-model research | Research; M12-A diagnostics; training paused | [Repository](https://github.com/keepithandy/plex-nano) · [Roadmap](https://github.com/keepithandy/plex-nano/blob/master/PLEX-MASTER-ROADMAP.md) |
| **Ashfall** | 3D survival / extraction horror | Internal solo playtest; village production | [Repository](https://github.com/keepithandy/Ashfall) · [Village masterplan](https://github.com/keepithandy/Ashfall/blob/main/docs/CROSSROADS_VILLAGE_MASTERPLAN_V3.md) |
| **DungeonDex** | Browser dungeon crawler | Commercial game; private source | [Public game page](https://northline-studio.itch.io/dungeondex) |
| **Last Stop Motel** | Three.js management game | 1.1.0 source release | [Repository](https://github.com/keepithandy/last-stop-motel) · [Builds](https://github.com/keepithandy/last-stop-motel/actions) |
| **Outpost Zero** | Sci-fi colony strategy | 1.0.0 playable source build | [Repository](https://github.com/keepithandy/outpost-zero) · [Field manual](https://github.com/keepithandy/outpost-zero/blob/main/docs/FIELD_MANUAL.md) |
| **Pulse Engine** | Deterministic simulation library | Pre-alpha | [Repository](https://github.com/keepithandy/pulse-engine) · [Roadmap](https://github.com/keepithandy/pulse-engine/blob/main/docs/PULSE-ENGINE-DEVELOPMENT-ROADMAP.md) |
| **Merge Guard** | Pull-request risk analysis | Free preview 1.3.0-beta.2; newer source work | [Repository](https://github.com/keepithandy/merge-guard) · [Preview](https://github.com/keepithandy/merge-guard/releases/tag/v1.3.0-beta.2) |
| **Stackquay** | Self-hosted app infrastructure | 1.0.0 release | [Repository](https://github.com/keepithandy/stackquay) · [Release](https://github.com/keepithandy/stackquay/releases/tag/v1.0.0) |

---

<a id="research"></a>

## 02 / PLEX — independent model research

<div align="center">

[![Plex research](https://img.shields.io/badge/PLEX-LOCAL_CODING_RESEARCH-7257a5?style=for-the-badge&labelColor=151933)](https://github.com/keepithandy/plex-nano)
![Nano](https://img.shields.io/badge/NANO-27.6M-18786c?style=for-the-badge&labelColor=151933)
![600M](https://img.shields.io/badge/600M-M11_CHECKPOINT-3567a5?style=for-the-badge&labelColor=151933)

**Random initialization → controlled training → measured behavior → reproducible improvement**

</div>

I am exploring whether compact coding models can become genuinely useful for focused repository tasks without inheriting pretrained weights. Plex uses established Transformer methods, PyTorch and fitted tokenization; the independence claim concerns the origin of the weights, not invention of the entire architecture.

### 02.1 / Model registry

| Research line | Exact parameter count | Role |
| :--- | ---: | :--- |
| Plex Nano | 27,566,080 | Controlled scratch-trained HTML/CSS/JavaScript research baseline |
| Plex 600M | 600,372,480 | Separate scratch-initialized model; current local checkpoint research |
| Local coding console | Not a model | Built-in editing, verification, diff, undo and optional model suggestions |

The Nano and 600M parameter counts differ by approximately **21.8×**. They are distinct model lines, not evidence that the larger model is 21.8 times more capable.

### 02.2 / Where the behavior comes from

~~~mermaid
flowchart TD
    A[User supplies code] --> B{Request routing}
    B -->|Supported bounded edit| C[Deterministic Python editor]
    B -->|Free-form request| D[Local Plex 600M checkpoint]
    C --> E[Verified buffer edit]
    E --> F[Review diff / undo / save copy]
    D --> G[Model suggestion or explicit empty EOS]
    G --> H[Review separately]
~~~

The console protects original files, separates built-in behavior from model suggestions, and provides a reviewable editing workflow. A deterministic rename that succeeds is not a model inference success.

### 02.3 / Measured research — M11 and Phase 2

| Experiment | Outcome | Interpretation |
| :--- | :--- | :--- |
| M11 step 200, familiar training copies | **2 / 2 exact** | Learned the familiar line patterns |
| M11 step 200, unseen identifier copies | **0 / 2 exact** | Repeated the familiar identifier instead of copying the new one |
| M11 four distinct prompts | **4 / 4 correct digit and stop** | Correct stopping and digit behavior did not guarantee source copying |
| M11 changed prompt formats | **8 / 8 immediate EOS** | Severe prompt-format sensitivity |
| Phase 2 built-in editor | **20 / 20 edits; 13 / 13 refusals** | Deterministic editor scorecard, not model intelligence |
| Phase 2 raw 600M comparison | **0 / 20 exact edits per format** | Two formats yielded 66 / 66 immediate EOS generations across 33 cases each |

~~~text
M11 EXACT LINE + EOS                    2 distinct prompts per split
Familiar training copies  ██   2/2
Unseen identifier copies   ░░   0/2

PHASE 2 — 20 EDIT CASES                 each block represents 1 case
Built-in editor            ████████████████████  20/20
Raw checkpoint             ░░░░░░░░░░░░░░░░░░░░   0/20
~~~

The Phase 2 rows measure different execution paths on the same bounded edit cases. They do not establish broad coding capability. Read the [Phase 2 scorecard](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX_PHASE_2_START.md), [M11 evidence and M12 plan](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX_M11_FINAL_INVESTIGATION_M12_PLAN.md), and [model README](https://github.com/keepithandy/plex-nano).

### 02.4 / Experiment progression

| Stage | Research focus | Evidence boundary |
| :--- | :--- | :--- |
| Nano | Small-model baseline and domain coding tasks | Historical controlled research |
| M7 | 600M initialization and bounded training | Origin of the separate model lineage |
| M9 | Continue from Plex M7 weights | Bounded checkpoint; not a competent general editor |
| M11 | Diagnose generation and EOS behavior | Step-200 owner-run results documented |
| M12-A | Teacher-forced source conditioning and evidence audit | Diagnostic implemented; local receipt reported; not independently reproduced |
| M12-B/C | Candidate corpus and bounded learning experiments | Blocked pending rights, audit, comparison, budget and explicit approval |
| M13 | Future evidence-driven improvement | Proposal, not a trained model |

> [!IMPORTANT]
> [PR #235](https://github.com/keepithandy/plex-nano/pull/235) merged the M12 receipt-verification, data-admission and training-free safety contracts. Teacher forcing supplies the correct target prefix to the model and does not establish autonomous copying. The local receipt bytes have not been independently obtained. No new optimizer updates, checkpoint writes, final-holdout access or M13 learning are claimed. Training remains paused.

### 02.5 / Research library

| Record | Purpose |
| :--- | :--- |
| [Master roadmap](https://github.com/keepithandy/plex-nano/blob/master/PLEX-MASTER-ROADMAP.md) | Milestones, measured starting point, acceptance gates |
| [600M architecture](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX-600M-ARCHITECTURE-REVIEW.md) | Model design and architecture review |
| [Training workspace](https://github.com/keepithandy/plex-nano/tree/master/training) | Training implementation and research workflow |
| [Phase 1 audit](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX_PHASE_1_AUDIT.md) | Supplied-file editing safeguards |
| [M12-A source conditioning](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX_M12_A_SOURCE_CONDITIONING.md) | Gold-token ranks, fitted-vocabulary NLL and identifier contrast |
| [M12-A data admission](https://github.com/keepithandy/plex-nano/blob/master/docs/PLEX_M12_A_DATA_ADMISSION.md) | Corpus provenance, rights and admission constraints |
| [M12 evidence reconciliation](https://github.com/keepithandy/plex-nano/pull/235) | Merged research-only verification changes |

---

<a id="games"></a>

## 03 / NORTHLINE — game development

<div align="center">

[![Northline](https://img.shields.io/badge/NORTHLINE-GAME_DEVELOPMENT-313b36?style=for-the-badge&logo=itchdotio)](https://northline-studio.itch.io/)
![Focus](https://img.shields.io/badge/FOCUS-PLAYABLE_SYSTEMS-805646?style=for-the-badge)

</div>

### 03.1 / A S H F A L L

**Enter the quiet. Find what remains. Make it home.**

[![Ashfall](https://img.shields.io/badge/ASHFALL-EXTRACTION_HORROR-805646?style=for-the-badge)](https://github.com/keepithandy/Ashfall)
![Godot](https://img.shields.io/badge/GODOT-4.7.2-478cbf?style=flat-square&logo=godotengine&logoColor=white)
![PC](https://img.shields.io/badge/PLATFORM-PC_FIRST-313b36?style=flat-square)
![Stage](https://img.shields.io/badge/STAGE-INTERNAL_PLAYTEST-b79a61?style=flat-square)

Ashfall is a first-person survival extraction horror project built around grounded environments, dangerous exploration and meaningful return. The world is intended to feel abandoned recently, rather than uniformly devastated.

| Production pillar | Direction |
| :--- | :--- |
| World | Rural architecture, terrain, paths, believable clutter and living vegetation |
| Horror | Moonlit visibility, isolation, localized practical lights and environmental sound |
| Expedition | Search, recover supplies, manage risk and extract |
| Progression | Safehouse preparation, recovery, storage, trading and persistent upgrades |
| Platform | Windows PC, solo first; co-op deferred |

~~~mermaid
flowchart LR
    A[Safehouse / prepare] --> B[Deploy / briefing]
    B --> C[Explore / scavenge]
    C --> D{Risk or return?}
    D -->|Continue| C
    D -->|Extract| E[Recovery / rewards]
    D -->|Failure| F[Resolve losses]
    E --> A
    F --> A
~~~

#### Crossroads / Area 01 — the environment production program

| World measure | Documented baseline | Masterplan V3 target |
| :--- | :--- | :--- |
| Central physical terrain | 360 × 420 m | Approx. 750 × 1,000 m settlement envelope |
| Outer countryside | 1,400 × 1,500 m | Retain initially; promote needed terrain |
| Residences | 12 established sites | 28–36 total, staged |
| Districts | Existing dispersed destinations | Five connected identities plus creek corridor |
| Routes | Main road and two back tracks | Four meaningful route families |
| Creek crossings | One authored candidate | Two traversable crossings |

These are design targets, not completed geometry or promises. The approved [Crossroads Village Masterplan V3](https://github.com/keepithandy/Ashfall/blob/main/docs/CROSSROADS_VILLAGE_MASTERPLAN_V3.md) defines the South Road police safehouse, village center, north hamlet, western agricultural edge and eastern orchard/hillside, with the creek as a connecting landscape corridor.

#### Production checkpoints

| Milestone | Documented scope | Status |
| :--- | :--- | :--- |
| Foundation | Reusable scenes, terrain and architecture | Retained |
| Crossroads walkthrough | First-person navigation, interiors, assets and audio | Implemented candidate; acceptance open |
| Operation 01 | Recovery objective, hostile, extraction and failure | Playable milestone; continuous acceptance open |
| Persistent return | Recovery stash, supplies, trade and upgrades | Prototype; acceptance open |
| Village expansion | Staged masterplan work packages | Active development |
| Solo campaign | Additional expeditions and a complete ending | Planned |
| Two-player co-op | Shared pickup and extraction behavior | Deferred |

The latest reviewed main revision, [8f9539f9](https://github.com/keepithandy/Ashfall/commit/8f9539f958371f6e9933148fa9b813fc28a88515), makes the live police mission and V7 startup explicit and adds incomplete-initialization diagnostics. Actual Windows playtest acceptance, visual brightness/readability, full mission continuity and release performance are not established by this profile audit.

**Production archive:** [Art overhaul](https://github.com/keepithandy/Ashfall/blob/main/docs/PRODUCTION_ASSET_OVERHAUL.md) · [Production backlog](https://github.com/keepithandy/Ashfall/blob/main/docs/CROSSROADS_PRODUCTION_BACKLOG.md) · [Safehouse economy](https://github.com/keepithandy/Ashfall/blob/main/docs/CROSSROADS_SAFEHOUSE.md) · [Operation 01](https://github.com/keepithandy/Ashfall/blob/main/docs/CROSSROADS_FIRST_EXPEDITION.md) · [Development history](https://github.com/keepithandy/Ashfall/commits/main/) · [Validation](https://github.com/keepithandy/Ashfall/actions)

### 03.2 / DungeonDex

[![Play DungeonDex](https://img.shields.io/badge/DUNGEONDEX-ITCH.IO-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://northline-studio.itch.io/dungeondex)

A commercial browser dungeon crawler focused on short runs, loot, gear progression, contracts and persistent player records. The project also represents my work on mobile-first interface design and Blender equipment/item modeling.

**Source is private.** Public builds and product updates are available through the [game page](https://northline-studio.itch.io/dungeondex). No unpublished release statistics or internal implementation details are asserted here.

### 03.3 / Last Stop Motel

[![Motel](https://img.shields.io/badge/LAST_STOP_MOTEL-1.1.0-18786c?style=for-the-badge)](https://github.com/keepithandy/last-stop-motel)
![Three.js](https://img.shields.io/badge/THREE.JS-3D_SIMULATION-242424?style=flat-square&logo=threedotjs)

A complete offline single-player management game: inherit a roadside motel, manage arrivals, restore rooms, assign staff and settle the debt over seven nights.

| Content | Documented implementation |
| :--- | :--- |
| Campaign | 7 chapters, 14 story decisions, 3 difficulties, endings and endless play |
| Property | 10 modeled rooms, 3 renovation levels, 6 functional improvements |
| People | 10 traveler archetypes, 3 staff roles |
| Progress | Browser-local persistence, validated import/export, recovery saves |
| 1.1.0 update | Guestbook, room histories, returning visitors and familiarity bonuses |
| Distribution | Source-rebuilt Pages workflow and tested offline ZIP artifact |

Use a successful build artifact from [GitHub Actions](https://github.com/keepithandy/last-stop-motel/actions) for the current offline package; the root checked-in bundle is older. Physical-device and full rendering validation remain separate from automated campaign checks.

[Source](https://github.com/keepithandy/last-stop-motel) · [Version 1.1.0 commit](https://github.com/keepithandy/last-stop-motel/commit/df39d2776b4f9f39425400a30071b9ea94fc6d42) · [Release notes](https://github.com/keepithandy/last-stop-motel/blob/main/RELEASE-NOTES.md)

### 03.4 / OUTPOST ZERO

[![Outpost Zero](https://img.shields.io/badge/OUTPOST_ZERO-1.0.0-ffc277?style=for-the-badge&labelColor=0c1420)](https://github.com/keepithandy/outpost-zero)
![Runtime](https://img.shields.io/badge/RUNTIME_DEPENDENCIES-ZERO-18786c?style=flat-square)

**A dying star. One last settlement. Build something worth finding.**

A local-first browser colony simulation with a custom mission-control interface, native JavaScript modules, seeded world events and bounded offline restoration.

<div align="center">

| **42** | **9** | **6** | **5** |
| :---: | :---: | :---: | :---: |
| Sector nodes | Building types | Research protocols | Campaign chapters |

</div>

The production chain connects scrap, alloy, power, workforce, rations and research signal. Three expedition missions, upgradeable modules, resource caps and campaign progression provide a complete playable loop. The original vector interface uses a shared SVG sprite, event-driven map redraws and a one-second simulation step.

**Research-backed design:** [Performance notes](https://github.com/keepithandy/outpost-zero/blob/main/docs/PERFORMANCE.md) connect browser guidance on input delay, page visibility, long tasks and SVG icons to concrete implementation choices. The documented 16 engine scenario tests and syntax/ID checks passed in the development environment; no competitive speed, real-device performance or deployment claim follows from that.

[Source and local launch](https://github.com/keepithandy/outpost-zero) · [Field manual](https://github.com/keepithandy/outpost-zero/blob/main/docs/FIELD_MANUAL.md) · [Performance research](https://github.com/keepithandy/outpost-zero/blob/main/docs/PERFORMANCE.md)

---

<a id="systems"></a>

## 04 / Systems engineering & developer infrastructure

### 04.1 / PULSE ENGINE — deterministic worlds

[![Pulse](https://img.shields.io/badge/PULSE_ENGINE-PRE_ALPHA-7257a5?style=for-the-badge)](https://github.com/keepithandy/pulse-engine)
[![Engine quality](https://github.com/keepithandy/pulse-engine/actions/workflows/engine-quality.yml/badge.svg?branch=main)](https://github.com/keepithandy/pulse-engine/actions/workflows/engine-quality.yml)

A reusable, framework-independent JavaScript simulation core. Game content, story and presentation remain separate from the engine.

~~~mermaid
flowchart LR
    A[Actions / input] --> B[Rules and systems]
    B --> C[State transition]
    C --> D[Immutable event records]
    C --> E[Snapshots / persistence]
    D --> F[Diagnostics / replay]
    E --> F
~~~

| Capability | Engineering focus |
| :--- | :--- |
| Dispatch and event ordering | Explicit, synchronous state transitions |
| Seeded randomness | Repeatable decisions and scenarios |
| Time and scheduling | Controlled ticks and deferred actions |
| Snapshots / persistence | Serializable state and compatibility checks |
| Entity/component world | Generic content-independent representation |
| Diagnostics | Scenario execution, divergence inspection and reproducibility |
| Dashboard | Simulator control room V2 merged in [PR #49](https://github.com/keepithandy/pulse-engine/pull/49) |

The roadmap records a historical baseline of **43 passing tests**, **96.22% line coverage** and **91.11% branch coverage** at the pinned October 17 reviewed revision. These are not current-head measurements. The roadmap's 20/100 completion figure is a dated tracker snapshot; it is not an updated percentage or a release certification. Outpost Zero is a **planned** separate integration target, not an asserted existing Pulse dependency.

[Roadmap and baseline audit](https://github.com/keepithandy/pulse-engine/blob/main/docs/PULSE-ENGINE-DEVELOPMENT-ROADMAP.md) · [Engine contracts](https://github.com/keepithandy/pulse-engine/blob/main/docs/engine-contracts.md) · [Source](https://github.com/keepithandy/pulse-engine)

### 04.2 / MERGE GUARD — evidence before merge

[![Merge Guard](https://img.shields.io/badge/MERGE_GUARD-FREE_PUBLIC_PREVIEW-3567a5?style=for-the-badge)](https://github.com/keepithandy/merge-guard)
[![Preview](https://img.shields.io/badge/RELEASE-1.3.0--beta.2-53617a?style=flat-square)](https://github.com/keepithandy/merge-guard/releases/tag/v1.3.0-beta.2)

A deterministic pull-request risk analyzer and targeted check planner that identifies changed files, likely breakpoints and checks worth considering. It works locally without requiring an AI provider or API key and does not execute discovered project commands.

~~~mermaid
flowchart LR
    A[Git diff] --> B[Deterministic rules]
    B --> C[Findings and explanations]
    C --> D[Targeted check plan]
    D --> E[Maintainer review]
~~~

| Source capabilities | Boundaries |
| :--- | :--- |
| CLI and reusable GitHub Action | Decision support, not automatic merge approval |
| Risk rules and targeted checks | Fixture behavior does not prove field accuracy |
| Configuration and local setup | Newer source features are not necessarily in the published preview |
| Policy packs and report comparison | Hosted Pro/Team work is parked; Free scanner remains MIT |

#### Research integrity / stopped pilot

The preregistered September 2026 pilot recorded **12/140 actionable precision (8.6%)** and **12/35 supported-scope recall (34.3%)**; critical recall was not measurable because there were no qualifying high-severity cases. The pilot stopped. Those historical results are not claims about current Free-beta accuracy and have not been silently relabeled as successful.

[Free development roadmap](https://github.com/keepithandy/merge-guard/blob/main/docs/PHASE_ROADMAP.md) · [Optional independent evaluation](https://github.com/keepithandy/merge-guard/blob/main/docs/OPTIONAL_INDEPENDENT_EVALUATION_PROTOCOL.md) · [Public preview](https://github.com/keepithandy/merge-guard/releases/tag/v1.3.0-beta.2)

### 04.3 / STACKQUAY — your next application's foundation

[![Stackquay](https://img.shields.io/badge/STACKQUAY-1.0.0-18786c?style=for-the-badge)](https://github.com/keepithandy/stackquay)
[![CI](https://github.com/keepithandy/stackquay/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/keepithandy/stackquay/actions/workflows/ci.yml)

Self-hosted application infrastructure using Django 5.2 LTS, Django REST Framework and Python 3.12. Start locally with SQLite; deploy with PostgreSQL, Redis, Gunicorn and Caddy through Docker Compose.

| Foundation | Included scope |
| :--- | :--- |
| Accounts | Login, profiles, recovery, session expiration, optional verified signup |
| Private data | Owner-scoped CRUD, UUIDs, validation, filtering and pagination |
| Administration | Users, groups, permissions, token revocation, admin change history |
| Operations | HTTPS configuration, health checks, structured logs, backup/restore commands |
| Delivery | Migrations, OpenAPI docs, dependency locks, automated checks and release archives |

~~~mermaid
flowchart LR
    A[Browser or API client] --> B[Caddy / HTTPS]
    B --> C[Gunicorn / Django]
    C --> D[(PostgreSQL)]
    C --> E[(Redis)]
    C --> F[Admin and health endpoints]
~~~

A reusable foundation is not a security certification for every derivative application. Review the deployment guide, configure credentials, validate backups and assess the application's own threat model before production use.

[Source and setup](https://github.com/keepithandy/stackquay) · [1.0.0 release](https://github.com/keepithandy/stackquay/releases/tag/v1.0.0)

### 04.4 / Additional development

Earlier portfolio work has included fictional command interfaces, guild-management prototypes, Blender asset production, Unreal Engine encounter experiments and private paper-trading simulation research. These are part of my development background, not claims of new public releases. The public directory above is restricted to projects whose current repository or product surface could be established in this review. Private implementation details are not published here.

---

<a id="progress"></a>

## 05 / Development intelligence

### Portfolio readiness matrix

| Project | Implemented evidence | Next evidence gate |
| :--- | :--- | :--- |
| Plex | Two weight lineages, console and controlled diagnostic tooling | Independent receipt verification and data admission; then approved experiments |
| Ashfall | Environment and solo expedition prototype, safehouse progression, staged masterplan | Windows startup, navigation, full mission and performance acceptance |
| Last Stop Motel | Complete campaign source and 1.1.0 guestbook | Verify distribution artifact and physical-device behavior |
| Outpost Zero | 1.0.0 source, 16 documented engine scenarios | Verify hosting, mobile behavior and measured performance |
| Pulse Engine | Simulation contracts, tests, dashboard | Continue compatibility, persistence and integration gates |
| Merge Guard | Published beta and deterministic review tooling | Reproducible Free regressions and independent field evidence if pursued |
| Stackquay | 1.0.0 release and documented deployment foundation | Deployment-specific security and operational checks |
| DungeonDex | Public commercial product surface | Product-specific release verification via public game page |

### Research and production timeline

| Date / period | Recorded milestone |
| :--- | :--- |
| September 2026 | Merge Guard's preregistered pilot stopped; preserved as historical evidence |
| October 17, 2026 | Pulse Engine baseline audit and 100-work-item roadmap |
| October 17–18, 2026 | Stackquay 1.0.0 and Last Stop Motel 1.1.0 portfolio checkpoints |
| November 3, 2026 | Pulse simulator dashboard V2 merged |
| November 2026 | Plex 600M M11 experiments, console safeguards and Phase 2 comparisons |
| November 20, 2026 | Outpost Zero 1.0.0 playable source launch |
| December 5–7, 2026 | Ashfall environment, extraction, asset and safehouse passes |
| December 7, 2026 (US Eastern) | Plex M12 evidence-audit PR #235 merged; no new training claimed |
| December 10, 2026 | Ashfall Crossroads masterplan V3 and explicit police/V7 startup diagnostics |

### Repository revision ledger

The following are default-branch heads inspected for this profile refresh, **not** assertions that every head passed all tests. Follow the commit links for exact source and the Actions links for subsequent workflow results.

| Repository | Ref | Reviewed head | Most recent source direction |
| :--- | :--- | :--- | :--- |
| Ashfall | main | [8f9539f9](https://github.com/keepithandy/Ashfall/commit/8f9539f958371f6e9933148fa9b813fc28a88515) | Police/V7 entry and initialization diagnostics |
| Plex | master | [884e6eab](https://github.com/keepithandy/plex-nano/commit/884e6eabf231fc8e70aad5707a1e0c5175ef96a8) | Merge M12 evidence audit |
| Pulse Engine | main | [d7d05cec](https://github.com/keepithandy/pulse-engine/commit/d7d05cecea71e5b325fbfea25acc09c4fb54e3fb) | Simulator dashboard V2 |
| Merge Guard | main | [1675b1c5](https://github.com/keepithandy/merge-guard/commit/1675b1c57f21a3e2209d46fc9124f006834e5b3a) | Fail closed on invalid Git diff evidence |
| Last Stop Motel | main | [df39d277](https://github.com/keepithandy/last-stop-motel/commit/df39d2776b4f9f39425400a30071b9ea94fc6d42) | 1.1.0 guestbook and tested builds |
| Stackquay | main | [3c0e95a7](https://github.com/keepithandy/stackquay/commit/3c0e95a7315b5e7acca8d38d2de60b6b3b4024a5) | Documentation and branding |
| Outpost Zero | main | [b7786078](https://github.com/keepithandy/outpost-zero/commit/b77860782ed6736f0b12c33ca6fe41d952ab81a0) | Playable v1 colony simulation |

---

<a id="evidence"></a>

## 06 / Research index & verification

| Discipline | What can be inspected | What remains separate |
| :--- | :--- | :--- |
| Small-model learning | [Plex experiments](https://github.com/keepithandy/plex-nano/blob/master/README.md#research) | Generalization, raw-model competence and independent local reproduction |
| Environment production | [Ashfall asset records](https://github.com/keepithandy/Ashfall/blob/main/docs/PRODUCTION_ASSET_OVERHAUL.md) | Human traversal, screenshots on current revision, measured hardware performance |
| Deterministic systems | [Pulse contracts and roadmap](https://github.com/keepithandy/pulse-engine/blob/main/docs/PULSE-ENGINE-DEVELOPMENT-ROADMAP.md) | Current-head coverage and integration maturity |
| Review tooling | [Merge Guard roadmap](https://github.com/keepithandy/merge-guard/blob/main/docs/PHASE_ROADMAP.md) | Independent accuracy and real-world false-positive rates |
| Browser performance | [Outpost Zero research](https://github.com/keepithandy/outpost-zero/blob/main/docs/PERFORMANCE.md) | Real-device latency, memory and field benchmarks |
| Game distribution | [Motel release notes](https://github.com/keepithandy/last-stop-motel/blob/main/RELEASE-NOTES.md) | Physical-device acceptance and current artifact verification |
| Web infrastructure | [Stackquay architecture](https://github.com/keepithandy/stackquay/blob/main/README.md#architecture) | Deployment-specific hardening, load and recovery drills |

### Live validation links

[**Plex Actions**](https://github.com/keepithandy/plex-nano/actions) · [**Ashfall Actions**](https://github.com/keepithandy/Ashfall/actions) · [**Pulse Actions**](https://github.com/keepithandy/pulse-engine/actions) · [**Merge Guard Actions**](https://github.com/keepithandy/merge-guard/actions) · [**Motel Actions**](https://github.com/keepithandy/last-stop-motel/actions) · [**Outpost Actions**](https://github.com/keepithandy/outpost-zero/actions) · [**Stackquay Actions**](https://github.com/keepithandy/stackquay/actions)

### Engineering principles

| Principle | Applied practice |
| :--- | :--- |
| **Build the real thing** | Prioritize playable loops, useful tools and measured behavior over cosmetic progress. |
| **Separate claims from evidence** | Label plans, implementations, automated checks and independently reproduced results. |
| **Keep systems inspectable** | Prefer explicit state, bounded effects, reproducible inputs and documented failures. |
| **Local first where practical** | Keep inference, simulations, saves and tooling local when appropriate. |
| **Preserve boundaries** | Review diffs, respect data rights, protect private source, and never confuse a test with certification. |
| **Expand deliberately** | Stabilize a narrow useful system before adding broader scope. |

---

<a id="technology"></a>

## 07 / Technology atlas

<div align="center">

**MODEL RESEARCH**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)

**GAMES & INTERACTION**

![Godot](https://img.shields.io/badge/Godot-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-313b36?style=for-the-badge)
![Three.js](https://img.shields.io/badge/Three.js-242424?style=for-the-badge&logo=threedotjs)
![Blender](https://img.shields.io/badge/Blender-F5792A?style=for-the-badge&logo=blender&logoColor=white)

**WEB & SYSTEMS**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

**INFRASTRUCTURE & DELIVERY**

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

---

## 08 / Find my work

<div align="center">

[![Repositories](https://img.shields.io/badge/BROWSE-PUBLIC_REPOSITORIES-181717?style=for-the-badge&logo=github)](https://github.com/keepithandy?tab=repositories)
[![Games](https://img.shields.io/badge/NORTHLINE-GAMES-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://northline-studio.itch.io/)

**Small models. Real games. Inspectable systems.**

<sub>KEEPITHANDY / PORTFOLIO FIELD RECORD / 2026.12.10</sub>

<sub>Documentation and source audit, not a new execution of every project's tests. Third-party badge availability is independent of the repositories; text and links remain usable without images.</sub>

</div>
