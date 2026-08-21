<!-- Generated from docs/. Do not edit this wiki page directly. -->

> This page is generated from the repository documentation. Changes belong in `docs/`.

# Eurorack Panel Generator Documentation

Eurorack Panel Generator is a YAML-driven tool for reproducible Eurorack front-panel CAD and
manufacturing workflows. One source model can produce editable KiCad PCB projects, standard/ENIG PCB
variants, 1:1 overlays, metal fabrication files and timestamped Gerber/drill ZIP packages.

The project is **unreleased / pre-alpha**. These pages document the current development contract; they
do not imply a stable `0.1.0` API.

## Documentation map

- [Getting Started](Getting-Started) — source execution through KiCad/Gerber output.
- [CLI Reference](CLI-Reference) — commands, overwrite policy and manufacturing export.
- [Core Concepts](Core-Concepts) — model, connections, typography and manufacturing semantics.
- [Complete YAML Reference](YAML-Reference) — exact panel, algorithm and variant construction.
- [Variants](Variants) — PCB standard/ENIG, overlay and metal policies.
- [Manufacturing](Manufacturing) — KiCad projects, provenance, licenses and Gerber ZIPs.
- [Submodule Integration](Submodule-Integration) — host-repository integration model.
- [CI Integration](CI-Integration) — automated generation and KiCad qualification.
- [Architecture](Architecture) — source structure, determinism and ownership contracts.
- [Source Code Reference](Source-Code-Reference) — Doxygen, docstrings and naming policy.
- [Development](Development) — local quality gates and regression expectations.
- [Troubleshooting](Troubleshooting) — common setup/build/manufacturing errors.
- [FAQ](FAQ) — recurring workflow and licensing questions.
- [Engineering References](Engineering-References) — upstream mechanical, KiCad, Doxygen and license provenance.

## Source-of-truth policy

`docs/` is canonical. `.github/workflows/wiki.yml` publishes a generated GitHub Wiki mirror. Direct
changes to managed Wiki pages are overwritten by the next sync.

The same principle applies to CAD: YAML is source; generated KiCad/vector/manufacturing files are
derived artifacts.

<p align="center">
  From Munich with 🖤
</p>
