<!-- Generated from docs/. Do not edit this wiki page directly. -->

> This page is generated from the repository documentation. Changes belong in `docs/`.

# Eurorack Panel Generator Documentation

Eurorack Panel Generator is a **general declarative front-panel generator for Eurorack modules**. It is not a Drift-specific tool and does not require algorithms, firmware integration, or a predefined panel family. A static module can be described by one `panel.yaml`; optional inputs extend that model when a project needs multiple identities, manufacturing variants, or reusable artwork.

From the same declarative source, panelgen can produce editable KiCad projects, PCB/ENIG outputs, 1:1 overlays, metal-fabrication files, and timestamped Gerber/drill ZIP packages.

The project is **unreleased / pre-alpha**. These pages document the current development contract; they do not imply a stable `0.1.0` API.

## Start here

If you are new to panelgen, read these in order:

1. [Core Concepts](Core-Concepts) — what is mandatory, what is optional, and how the declarative model works.
2. [Getting Started](Getting-Started) — create and build a static panel first.
3. [Examples and Usage Patterns](Examples-and-Usage-Patterns) — static, artwork-heavy, alternative-derived, complex, and multi-variant projects.
4. [Complete YAML Reference](YAML-Reference) — exact schema and field semantics.
5. [CLI Reference](CLI-Reference) — validation, building, overwrite behavior, and Gerber export.

## Full documentation map

- [Getting Started](Getting-Started) — source execution through KiCad/Gerber output.
- [Examples and Usage Patterns](Examples-and-Usage-Patterns) — representative project shapes and when to use optional inputs.
- [CLI Reference](CLI-Reference) — commands, overwrite policy, and manufacturing export.
- [Core Concepts](Core-Concepts) — panel model, artwork, connections, typography, and manufacturing semantics.
- [Complete YAML Reference](YAML-Reference) — exact `panel.yaml` construction plus optional matrix and variant inputs.
- [Variants](Variants) — built-in KiCad Standard, PCB/ENIG, overlay, and metal policies.
- [Manufacturing](Manufacturing) — KiCad projects, provenance, licenses, and Gerber ZIPs.
- [Submodule Integration](Submodule-Integration) — host-repository integration model.
- [CI Integration](CI-Integration) — automated validation, generation, and KiCad qualification.
- [Architecture](Architecture) — source structure, determinism, and ownership contracts.
- [Source Code Reference](Source-Code-Reference) — Doxygen, docstrings, and naming policy.
- [Development](Development) — local quality gates and regression expectations.
- [Troubleshooting](Troubleshooting) — common setup/build/manufacturing errors.
- [FAQ](FAQ) — recurring workflow and licensing questions.
- [Engineering References](Engineering-References) — upstream mechanical, KiCad, Doxygen, and license provenance.

## Two representative examples

The repository intentionally carries examples with different shapes:

- `examples/FreeModular/Quantizer/` is a **static panel**. It needs only `panel.yaml` and demonstrates external SVG pictograms, circle artwork, free-standing text, and compact per-label typography.
- `examples/FreeModular/Drift/` is an **advanced matrix fixture**. It demonstrates optional `alternatives.yaml` and explicit output variants across many generated targets.

Neither example defines the scope of the generator. They exist to exercise different parts of the same general declarative model.

## Source-of-truth policy

`docs/` is canonical. `.github/workflows/wiki.yml` publishes a generated GitHub Wiki mirror. Direct changes to managed Wiki pages are overwritten by the next sync.

The same rule applies to CAD: YAML and referenced assets are source; generated KiCad/vector/manufacturing files are derived artifacts.

<p align="center">
  From Munich with 🖤
</p>
