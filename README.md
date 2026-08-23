# OpenChamber

**OpenChamber** is an open specification for a wiki-style organization of markdown text in worldbuilding projects.

An OpenChamber bundle is a directory tree of `.md` files that serves simultaneously as:

- the canonical source of truth for a fictional setting, readable by a human in any editor with minimal markdown functionality (only traversable relative links required); and
- a corpus consumable by an AI agent -- because status, provenance, and exposure are encoded in file names rather than in a database.

The specification fixes only the interoperability surface: plane suffixes, link rules, naming conventions, conformance criteria. The content model is left to the producer.

## Why it exists

Worldbuilding projects outgrow a single notebook at the same moment they start being worked on by AI agents. That combination creates failure modes no existing tool addresses cleanly:

- **Meta-commentary leaks into canon.** Design rationale, work-in-progress notes, and citations of external IP accrete inside canonical text unless there is a designated place for material that is "not yet part of the presentation."
- **Agents cannot tell status apart.** A machine extending your setting needs to know what is diegetic fact, what is authorial intent, and what is working material -- from the files alone.
- **Existing tools force tradeoffs.** SaaS worldbuilders lock the corpus in a cloud service; static site generators require a build step and a metadata model; personal knowledge vaults have no canon/publishing boundary at all.

OpenChamber occupies the unoccupied intersection: filesystem-native, build-free, agent-consumable content management with an explicit separation of diegetic canon from out-of-universe working material.

## Design principles

1. **Files are the database.** No schema, no IDs, slugs, or keys. A concept's identity is its path under `src/`; there is zero indirection between name and location.
2. **No build step.** The corpus must be readable as-is in any editor with minimal markdown support. Publishing is a filter over planes at distribution time, not a compilation.
3. **Status by suffix.** Logical blocks are marked with one-letter file suffixes (`.d.md`, `.r.md`), reminiscent of C header files: as short as possible while stating their purpose. A glob is all tooling needs to find a plane.
4. **Exposure decided at publishing time, not by file location.** All planes live co-located in the same repository; which planes a distribution includes is a publishing decision. This keeps working material discoverable by agents editing that concept without shipping it.
5. **Minimal conformance surface.** Three requirements: every concept has a source plane, links are relative markdown paths, and concept file names are unique across the bundle. Body structure, additional planes, and tooling are the producer's choice -- the format fixes interoperability, not content.
6. **Dual readership by design.** The same tree serves human and agent; there is no separate "agent view" to keep in sync.

## Comparison with existing solutions

No single existing framework covers all of: a worldbuilding-specific content model, compact separation of concerns, zero-tooling readability, relative links as URLs, and filesystem-centered management in a private team repo. Each neighbor gives up part of that combination:

| | SaaS worldbuilders (World Anvil, Campfire) | Site generators / docs frameworks (Hugo, Jekyll, MkDocs, Docusaurus) | PKM vaults (Obsidian, Logseq) | Narrative scripting (Yarn Spinner, Ink, Twine) | **OpenChamber** |
|---|---|---|---|---|---|
| Corpus is plain markdown in git | no -- cloud service with proprietary data model | yes | yes | partial -- text files, but compiled formats | yes |
| Readable with zero tooling | no -- requires the platform UI | no -- build step required | mostly -- `[[wikilinks]]` are editor-specific | no -- compiler/toolchain required | yes -- any markdown editor |
| Standard relative links only | n/a | yes | no | n/a | yes, by conformance rule |
| Canon vs. working material separation | partial (draft flags) | by convention only | by convention only | n/a | structural (planes + suffixes) |
| Publishing boundary in the model | platform-level | build configuration | none | n/a | plane filter at distribution time |
| Agent-consumable as-is | no -- API/proprietary format | yes, but post-build | partial | no | yes, by design |

**SaaS worldbuilders (World Anvil, Campfire).** Get domain structure right: typed entities, relationships, collaboration. But the corpus lives in a cloud service with its own data model and UI; you cannot `git clone` the setting or hand it to an agent as plain files. You cannot read the corpus without the platform -- the platform *is* the tooling.

**Static site generators (Hugo, Jekyll, Eleventy, Astro, Zola) and docs frameworks (MkDocs, Docusaurus).** Get filesystem content management and team workflows right. But they require a build step and a frontmatter-driven metadata model to produce output: the wiki is input to a compiler, not the source of truth itself. The no-build-step principle rejects this category deliberately -- the corpus must be readable as-is in any editor, and publishing is a plane filter, not a compilation.

**Local-first PKM vaults (Obsidian, Logseq).** Get plain files and offline operation right. But they are framed for personal knowledge: no notion of canon vs. working material, no publishing boundary, and their signature `[[wikilink]]` syntax is editor-specific -- exactly what the relative-links-only rule excludes.

**Narrative scripting formats (Yarn Spinner, Ink, Twine).** Get narrative-design specificity right, but they encode dialogue flow and logic with compilers and their own toolchains (`.yarn`, `.ink`). They are authoring languages for interactive text, not browsable setting corpora readable in any editor.

**Documentation taxonomies (Diátaxis).** The closest conceptual cousin: documents split by purpose and audience (tutorials / how-to / reference / explanation), with mixing types treated as failure. That is the same core insight as planes -- separate document status by audience -- but Diátaxis is for software documentation, purely conceptual, and prescribes no file naming, suffix notation, or tooling. It validates the reasoning without providing any of the mechanics.

## What OpenChamber deliberately does not do

- **Not a site generator.** No HTML output, theming, or deployment target. Any renderer can consume a published plane set; choosing one is out of scope.
- **Not secret management.** "Internal" means *excluded from distribution*, not encrypted or access-controlled. The repository itself is assumed trusted; confidentiality past that boundary (e.g., unreleased IP in research notes) is the producer's responsibility, handled by keeping the repo private and filtering planes at publish time.
- **No metadata model.** Frontmatter may appear but the spec neither requires nor interprets it. Identity comes from path, status from suffix -- nothing else.
- **No IDs or keys.** Path is identity. This removes all indirection at the cost that moving a concept moves its links -- deliberate friction against casual reorganization.
- **No mandated tooling.** The spec names no editor, linter, or link checker; local tooling that authors or edits a bundle is expected to compute file-relative paths and maintain them on move and rename, but which tools are the producer's choice.

## Provenance and status

OpenChamber was developed in practice on the Sixth Chamber worldbuilding project, where it governs a corpus of dash-named markdown under `src/` with source, design, and research planes in active use.
