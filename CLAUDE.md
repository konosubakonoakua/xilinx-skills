# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This is a collection of Claude Code **skills** — structured guides loaded via the Skill tool — for AMD Vivado/Vitis FPGA development workflows. It is not a buildable software project; it is a set of SKILL.md files that instruct Claude Code how to assist with specific FPGA tasks.

All skill documentation is written in Chinese. Commit messages follow conventional commits in English.

## Skill directory convention

Each skill lives in its own directory:

```
<skill-name>/
  SKILL.md          # Required. YAML frontmatter + guided workflow
  REFERENCE.md      # Optional. Detailed command/API syntax reference
  examples/         # Optional. Reference code or project templates
  references/       # Optional. Supplementary documentation
```

## SKILL.md format

Every SKILL.md starts with YAML frontmatter containing exactly two fields:

```yaml
---
name: <kebab-case-skill-name>
description: <Chinese description of when this skill should trigger, including cross-references to related skills>
---
```

The `description` field doubles as the **trigger condition** — it tells Claude Code when to load the skill. Descriptions should mention specific scenarios, commands, and reference related skills by their kebab-case name.

The body follows this pattern:
1. H1 title (Chinese descriptive name)
2. "何时使用此技能" section — when to trigger
3. Workflow/decision guide with tables
4. Quick-reference tables for commands/options/attributes
5. Common scenario examples
6. "相关技能" section — what to use next, referencing other skills by name

## Cross-skill linking

Skills reference each other using kebab-case names (e.g., `vivado-impl`, `vivado-tcl`). When a skill's workflow reaches a step handled by another skill, the document directs Claude Code to switch skills. This is the intended navigation mechanism.

## AMD documentation references

All skills cite specific AMD UG (User Guide) document numbers and versions, e.g., "基于 UG901 (v2025.2)". These are the authoritative sources the skill content is derived from. Do not invent UG numbers — use only those already referenced in the skill files.

## Current skill maturity

**Mature skills** (SKILL.md + REFERENCE.md, substantial content):
- `vitis-hls-synthesis` — C/C++ to RTL HLS synthesis (UG1399)
- `vivado-synth` — Synthesis strategies, attributes, resource inference (UG901)
- `vivado-constraints` — XDC/SDC timing and physical constraints (UG903)
- `vivado-analysis` — Timing analysis and closure (UG906)
- `vivado-sim` — Simulation flows (UG900)
- `vivado-impl` — Implementation strategies, place/route (UG904)
- `vivado-tcl` — TCL scripting and automation
- `vivado-debug` — Hardware debug with ILA/VIO (UG908)
- `pynq` — PYNQ image building for custom boards
- `petalinux` — PetaLinux embedded Linux build for Zynq/MPSoC/Versal

**Slim skills** (SKILL.md only, no REFERENCE.md):
- `axion-hdl` — AXI4-Lite register generator from YAML/TOML

**Minimal skills:**
- `xilinx-docs` — AMD documentation index (UG numbers, data sheets, app notes)
- `vivado-git` — Git integration for Vivado projects (stub, nearly empty)

## Adding a new skill

1. Create a directory with the kebab-case skill name
2. Add SKILL.md with YAML frontmatter (`name` + `description`)
3. Follow the established body structure (trigger conditions, decision tables, examples, related skills)
4. Add REFERENCE.md if the skill covers commands/APIs with detailed syntax
5. Add `examples/` or `references/` only if there is substantive reference content
6. Cross-link from at least one existing skill's "相关技能" section
