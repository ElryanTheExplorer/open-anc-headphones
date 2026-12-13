# Open ANC Headphones

Open-source active noise cancelling headphones with software-defined DSP, built from a Sony WH-1000XM4 chassis with custom electronics.

## Vision

Coordinated multi-layer noise cancellation that's smarter than consumer ANC — it knows what your speakers are playing and doesn't cancel your own music.

**The stack:**
- **IEMs** (Truthear Pures) — isolated detail channel, passive seal
- **Over-ear** (XM4 chassis, custom DSP board) — selective ANC: cancels environmental noise, passes speaker audio
- **Speakers** (Yamaha HS3) — room fill, bass, shared audio

**The pipeline:**
1. Room mics + headphone external mics pick up environment
2. Pensieve knows the speaker signal (it's generating it)
3. AEC subtracts predicted speaker contribution from mic pickup → pure noise
4. Invert the noise, mix with music, stream to headphone drivers
5. USB wired for desk use (skip Bluetooth latency)

## Hardware

- **Chassis:** Sony WH-1000XM4 (gutted — keep shell, drivers, mic array)
- **DSP:** RP2040 or similar MCU with ADC for mic inputs
- **DAC:** TI PCM3060 (24-bit, same as Ploopy headphones) or equivalent
- **Audio interface:** Behringer UMC202 (Midas preamps, headphone out for IEMs)
- **Speakers:** Yamaha HS3 monitors

## Software

- PipeWire audio routing on Pensieve (Debian, PW 0.3.65)
- Custom AEC (Acoustic Echo Cancellation) using measured room impulse response
- MFxLMS adaptive filter for real-time noise estimation
- Future: MCP server for full programmatic audio control

## Prior art

- [Ploopy Headphones](https://ploopy.co/headphones) — open-source RP2040 + PCM3060 headphones (no ANC)
- [PineBuds Pro](https://pine64.org/devices/pinebuds_pro/) — open-firmware ANC earbuds (binary blobs)
- [MIT Aurras](https://fpga.mit.edu/videos/2023/team31/report.pdf) — FPGA room-scale ANC student project
- [AV-RIR (CVPR 2024)](https://arxiv.org/html/2312.00834v2) — video-based room impulse response estimation

## Project structure

Based on the [ai-hardware-design-template](https://github.com/NielsonZoltan/ai-hardware-design-template) by NielsonZoltan.

## How we hold the bar

- **Connectivity has a written source of truth.** Each board's plaintext schematic is diffed against the KiCad netlist pin for pin (`tools/netlist_diff.py`); ERC 0 alone never signs off a sheet.
- **Every number is cited.** Datasheet facts carry document number, revision and section; part choices come from repeatable parametric searches (`tools/part_search.py`) with dated, committed results.
- **Decisions are numbered and approved.** Each board's scope doc records `XX-nn` decisions with who approved them and when; open items are tracked as `O-nn`.
- **Tools are regression-tested when they move.** When a tool is generalized or synced from a project, the old and new versions run on the same board and the outputs are byte-compared; comment-only edits are proven with an AST compare (`tools/same_code.py`). `tools/README.md` states for every tool what was actually run and what wasn't.
- **Releases are gated.** `tools/release.py` refuses to build outputs unless the board is committed and tagged and ERC, DRC, unconnected and schematic-parity counts are all zero at every severity.
- **Every lesson becomes a mechanism.** `LEARNINGS.md` pairs each thing that went wrong with the checklist item, template field or tool that prevents it; `CHECKLIST.md` gates each phase on them.
- **Lab notes separate measured from suggested.** ELN entries mark anything an agent proposed as `Suggested (not verified)` until a person measures it.

## Start a new project

1. **Make the repo:** click **Use this template** at the top of this page (or `gh repo create <owner>/<New-Repo> --private --template NielsonZoltan/ai-hardware-design-template`). Name it `<Part-or-Product>-<Purpose>` (e.g. `Board-M-TMS570LS3137`) and make it **private** (vendor footprints usually forbid redistribution). You get one fresh commit; `tools/` stays pinned to the same kicad-design-automation commit as here.
   ```
   git clone --recurse-submodules https://github.com/<owner>/<New-Repo>
   cd <New-Repo> && python tools/template_diff.py init     # records which template commit you started from
   git add template.toml && git commit -m "template.toml: start commit" && git push
   ```
   Later, `python tools/template_diff.py` lists what changed in the template since (new lessons, checklist items, fab profiles): files you haven't touched can be copied with `--take`, the rest are merged by hand (`--show FILE`), then `--done`. Bump `tools/` on its own, at phase starts, not mid hand pass.

   Without GitHub: `git clone --recurse-submodules` this repo, `rm -rf .git && git init`, `rm -rf tools && git submodule add https://github.com/NielsonZoltan/kicad-design-automation tools`, then `template_diff.py init --commit <template sha>`.

2. **Keep it off OneDrive/Dropbox.** Sync clients fight with KiCad lock files and `.git`. OneDrive holds datasheets and released outputs only.
3. **Fill in the project header** in `CHECKLIST.md` (name, owner, decision prefix, target fab/assembly, operating ambient) and in `CLAUDE.md` (the same facts, for the agent).
4. **Create each board** with `python tools/new_board.py <folder> --name "<Board name>" --prefix XX` (a fresh KiCad project, lib tables, and the doc templates named for the board). `hardware/BOARD/` is the skeleton it copies; leave it in place. Nothing requirement-specific (design rules, stack-up, parts) is pre-set: those come from the scope in Phase 1.
5. If a shared-infra repo exists (library, tools, standard), add it as a submodule: `git submodule add <url> infra`. Clone with `--recurse-submodules`; after a pull, `git submodule update --init`.
6. Work through `CHECKLIST.md` top to bottom. Each phase ends at a gate; don't start the next one until it passes.

## Layout

| Path | What it holds |
|---|---|
| `CHECKLIST.md` | **Start here.** Phase-by-phase checklist with gates, from intake to rev close-out |
| `LEARNINGS.md` | Why the checklist says what it says: collaboration, process, tool and hardware lessons, each with the rule it became |
| `CLAUDE.md` | Rules an agent follows in this repo (loaded automatically by Claude Code) |
| `docs/` | Project-wide docs: system pin map / interfaces, decisions that span boards, parts-selection notes |
| `docs/templates/` | Blank templates; copy into the board folder and rename |
| `docs/reference/` | Generic theory: part selection, why each part exists, KiCad + MCP toolchain setup and working method |
| `docs/datasheets/README.md` | Datasheet index (doc number, revision, link). PDFs live in OneDrive/SharePoint, not git |
| `hardware/BOARD/` | One KiCad project per board: `board.toml`, lib tables, `docs/`, `bom/`, `sim/`, `outputs/` (gitignored) |
| `hardware/BOARD/docs/ELN/` | Electronic lab notebook: one entry per working day per topic |
| `firmware/` | Bring-up and test firmware: the self-test pattern, debugger and scope lessons |
| `sim/examples/` | KiCad-ngspice simulation methods (e.g. buffer stability into big ceramic caps) |
| `fab/` | **Fab profiles: the fab's published limits** (JLCPCB 4- and 6-layer), with sources and dates. Master copy; a board picks one in `board.toml [fab] profile` and sets its own rules with margin against it. See `fab/README.md` |
| `tools/` | **[kicad-design-automation](https://github.com/NielsonZoltan/kicad-design-automation) as a git submodule**: the board-parameterized scripts (`python tools/<tool>.py --board hardware/BOARD`, config in `board.toml`). Catalog and versions in `tools/README.md`, per-tool reference and verification status in `tools/TOOLS.md`. Includes the LumenPnP stand / tray browser tool at `tools/pnp_stand/` |

The tools (now [kicad-design-automation](https://github.com/NielsonZoltan/kicad-design-automation)) were taken from Series-Infra and the motor-control repos starting 2026-11-13; each file says where it came from. When a project improves a generic tool, bring the change back to kicad-design-automation with its regression evidence (`tools/CONTRIBUTING.md`).

## Documents each board gets

| Doc (template) | Written in phase | Purpose |
|---|---|---|
| Scope and Decisions | 1 | Boundary, requirements with numbers, decisions `XX-nn`, open items `O-nn` |
| Datasheet Facts + pin list CSV | 1 | Every number the design depends on, with document and section citation |
| Plaintext Schematic | 2 | **Source of truth for connectivity**: parts table + exact netlist per sheet |
| MPN CSV | 2–4 | Manufacturer, MPN, stock-check date, substitutes |
| Layout Guide | 3 | Block-by-block placement/routing rules + release checklist |
| Bring-up Plan | 4 | Ordered steps with pass criteria, written **before** boards arrive |
| ELN entries | 5–6 | Daily record: Measured vs Suggested, reviewed by a person |
| Handoff / State README | any | Current state of a machine or process another person/agent will pick up |
| Lessons | 7 | What this rev taught, each paired with the rule/tool that prevents it next time |

## License

Code (`sim/**/*.py`, everything executable) is under the [GNU General Public License v3.0 or later](LICENSE) (GPL-3.0-or-later; versions published before 2026-12-07 were MIT); the tools in `tools/` are their own GPL-3.0-or-later repo. Documentation (checklists, learnings, templates, reference docs) is under [CC BY 4.0](LICENSE-docs).
