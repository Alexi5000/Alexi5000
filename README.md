# Alex Cinovoj

[![A terminal riding a tide: Alex. Build. Ship. TechTide AI.](assets/terminal-tide-com.gif)](https://alexcinovoj.com)

AI & Infra Engineer. Building AI that survives outside the demo.

I build AI integrations, agent tooling, and workflow automation. My background is 13 years in US enterprise IT, including MSP work, systems engineering, and cloud infrastructure. That experience shapes how I approach automation: permissions, failure handling, and a clear path to recovery.

[Website](https://alexcinovoj.com) · [LinkedIn](https://linkedin.com/in/alexcinovoj) · [X](https://x.com/AlexCinovoj) · [Substack](https://alexcinovoj.substack.com/)

## What I work on

- AI agents and MCP integrations connected to real business systems.
- Workflow automation with human approvals, logs, and recovery paths.
- TypeScript, Python, Go, Rust, React, Tailwind, ShadCN, TanStack Start, Supabase, Azure, and cloud infrastructure.

## Selected open source

- **[Binnacle](https://github.com/TechTideOhio/binnacle)** ![stars](https://img.shields.io/github/stars/TechTideOhio/binnacle?style=flat-square&label=stars&color=e3b341) - Unified, zero-FFI, pure-Rust evaluator agent orchestrating the 15-tool TideOS evaluation stack across autonomous coding agents.
- **[ClawKeeper](https://github.com/Alexi5000/ClawKeeper)** ![stars](https://img.shields.io/github/stars/Alexi5000/ClawKeeper?style=flat-square&label=stars&color=e3b341) - Agent control plane built around policy checks, spending controls, and audit logs.
- **[CipherClaw](https://github.com/Alexi5000/CipherClaw)** ![stars](https://img.shields.io/github/stars/Alexi5000/CipherClaw?style=flat-square&label=stars&color=e3b341) - TypeScript toolkit for investigating multi-agent runs, tracing errors, and inspecting failure paths.
- **[rea](https://github.com/morluto/rea)** ![stars](https://img.shields.io/github/stars/morluto/rea?style=flat-square&label=stars&color=e3b341) - Preserved DNS RCODE, EDNS extended RCODE, and OPCODE status in address attribution, plus truncation handling for EDNS and CNAME edge cases.
- **[openclaw](https://github.com/openclaw/openclaw)** ![stars](https://img.shields.io/github/stars/openclaw/openclaw?style=flat-square&label=stars&color=e3b341) - Fixed workspace-only agents failing to load their own generated images by extending the host media allowlist to include the state directory's media root.
- **[awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)** ![stars](https://img.shields.io/github/stars/Shubhamsaboo/awesome-llm-apps?style=flat-square&label=stars&color=e3b341) - Removed Python standard-library modules from requirements.txt so template installs stop pinning modules the interpreter already ships.
- **[claude-code-templates](https://github.com/davila7/claude-code-templates)** ![stars](https://img.shields.io/github/stars/davila7/claude-code-templates?style=flat-square&label=stars&color=e3b341) - Resolved duplicate official document-processing skill names, replaced VS Code Copilot tool names with valid Claude Code tools across 14 devops agents, and corrected an invalid git diff --since lookup.
- **[9router](https://github.com/decolua/9router)** ![stars](https://img.shields.io/github/stars/decolua/9router?style=flat-square&label=stars&color=e3b341) - Fixed Claude output-token telemetry in request details when translators store usage under Claude field names.
- **[auto-ontology](https://github.com/NVIDIA/auto-ontology)** ![stars](https://img.shields.io/github/stars/NVIDIA/auto-ontology?style=flat-square&label=stars&color=e3b341) - Cached the Prisma client singleton in production so each call reuses one PrismaClient and connection pool.
- **[cli-printing-press](https://github.com/mvanhorn/cli-printing-press)** ![stars](https://img.shields.io/github/stars/mvanhorn/cli-printing-press?style=flat-square&label=stars&color=e3b341) - Synced the canonical skill-verification AST walker with nested Cobra command helper traversal to eliminate cross-repo CI drift.
- **[printing-press-library](https://github.com/mvanhorn/printing-press-library)** ![stars](https://img.shields.io/github/stars/mvanhorn/printing-press-library?style=flat-square&label=stars&color=e3b341) - Fixed SEC EDGAR CLI JSON unmarshaling to accept both integer and zero-padded string CIK payloads across companyfacts, frames, and concept endpoints.
- **[Imagination Studio](https://github.com/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman)** ![stars](https://img.shields.io/github/stars/Keys-Wasserman/Imagination-Studio-by-keys-Wasserman?style=flat-square&label=stars&color=e3b341) - Gave each voice take and each music cue its own folder and a readable stem, and made takes findable by id across both layouts.
- **[signet](https://github.com/Signet-AI/signetai)** ![stars](https://img.shields.io/github/stars/Signet-AI/signetai?style=flat-square&label=stars&color=e3b341) - Added structured section extraction to parseMemory, made unimplemented migration sources throw instead of no-oping, and documented all nine integration connectors.
- **[OpenVoiceUI](https://github.com/MCERQUA/OpenVoiceUI)** ![stars](https://img.shields.io/github/stars/MCERQUA/OpenVoiceUI?style=flat-square&label=stars&color=e3b341) - Added ARIA roles and labels to AppShell modals and buttons, extracted hardcoded AppShell config from the template, and added jsconfig.json for IDE module resolution.
- **[terminal-ui](https://github.com/OpenKnots/terminal-ui)** ![stars](https://img.shields.io/github/stars/OpenKnots/terminal-ui?style=flat-square&label=stars&color=e3b341) - Added Solarized Dark, One Dark, and Gruvbox themes to the terminal component set.

<details>
<summary><b>The TideOS 15-Tool Eval Stack</b> (click to expand)</summary>

| Step | Engine | Focus |
|---|---|---|
| 01 | [reval](https://github.com/TechTideOhio/reval) ![stars](https://img.shields.io/github/stars/TechTideOhio/reval?style=flat-square&label=stars&color=e3b341) | Error analysis & causal Bayesian trace DAGs |
| 02 | [gild](https://github.com/TechTideOhio/gild) ![stars](https://img.shields.io/github/stars/TechTideOhio/gild?style=flat-square&label=stars&color=e3b341) | Stratified golden dataset authoring & lockfiles |
| 03 | [tessel](https://github.com/TechTideOhio/tessel) ![stars](https://img.shields.io/github/stars/TechTideOhio/tessel?style=flat-square&label=stars&color=e3b341) | Synthetic covering arrays ($P \times I \times C \times E$) |
| 04 | [assay](https://github.com/TechTideOhio/assay) ![stars](https://img.shields.io/github/stars/TechTideOhio/assay?style=flat-square&label=stars&color=e3b341) | Deterministic assertions & pure-Rust DB/RLS |
| 05 | [tide-rill](https://github.com/TechTideOhio/tide-rill) ![stars](https://img.shields.io/github/stars/TechTideOhio/tide-rill?style=flat-square&label=stars&color=e3b341) | Retrieval vs generation & faithfulness gating |
| 06 | [keel](https://github.com/TechTideOhio/keel) ![stars](https://img.shields.io/github/stars/TechTideOhio/keel?style=flat-square&label=stars&color=e3b341) | Trajectory scoring & 14-step cost/latency bug detection |
| 07 | [temper](https://github.com/TechTideOhio/temper) ![stars](https://img.shields.io/github/stars/TechTideOhio/temper?style=flat-square&label=stars&color=e3b341) | pass@k vs pass^k multi-trial reliability |
| 08 | [parley](https://github.com/TechTideOhio/parley) ![stars](https://img.shields.io/github/stars/TechTideOhio/parley?style=flat-square&label=stars&color=e3b341) | Multi-turn simulated users & sycophancy tests |
| 09 | [gavel](https://github.com/TechTideOhio/gavel) ![stars](https://img.shields.io/github/stars/TechTideOhio/gavel?style=flat-square&label=stars&color=e3b341) | LLM judge calibration & Rogan-Gladen debiasing |
| 10 | [poise](https://github.com/TechTideOhio/poise) ![stars](https://img.shields.io/github/stars/TechTideOhio/poise?style=flat-square&label=stars&color=e3b341) | Double-blind order-swapped pairwise adjudication |
| 11 | [plumb](https://github.com/TechTideOhio/plumb) ![stars](https://img.shields.io/github/stars/TechTideOhio/plumb?style=flat-square&label=stars&color=e3b341) | SplitMix64 bootstrap CIs & exact McNemar tests |
| 12 | [weir](https://github.com/TechTideOhio/weir) ![stars](https://img.shields.io/github/stars/TechTideOhio/weir?style=flat-square&label=stars&color=e3b341) | Fail-closed per-category CI regression gating |
| 13 | [eddy](https://github.com/TechTideOhio/eddy) ![stars](https://img.shields.io/github/stars/TechTideOhio/eddy?style=flat-square&label=stars&color=e3b341) | Online production sampling & CUSUM drift alerts |
| 14 | [tare](https://github.com/TechTideOhio/tare) ![stars](https://img.shields.io/github/stars/TechTideOhio/tare?style=flat-square&label=stars&color=e3b341) | CPST (Cost Per Successful Task) & Pareto release gates |
| 15 | [tether](https://github.com/TechTideOhio/tether) ![stars](https://img.shields.io/github/stars/TechTideOhio/tether?style=flat-square&label=stars&color=e3b341) | Failure harvesting, SimHash dedupe & release replay |

</details>

## How I work

I keep permissions narrow, make failures visible, and document how to operate what I build. I prefer a small system a team can maintain over a complicated one nobody owns.

## Background & community

Founder & CTO, [TechTide AI](https://techtideai.io) · CTO & Co-Founder, CPG Playbook

I also support developer communities as a [Lovable](https://github.com/lovablelabs) Senior Champion and Ambassador, and a Discord moderator at [TypeSafe AI](https://github.com/typesafe-ai).

[Work with me](https://techtideai.io/contact) · [Email](mailto:alex@techtideai.io)

Logs over vibes. Production over theater.

[Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Security](SECURITY.md)
