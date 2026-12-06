# OpenChamber

> **Version**: `0.2.0`

**OpenChamber** is an open specification for a wiki-style organization of markdown text.

It defines how a wiki harbours its data about a worldbuilding project, how it is linked and maintained -- so that the same source of truth can be read by a human in any editor with minimal markdown functionality (only traversable, relative links required) and consumed by an AI agent.

## Concepts

A **concept** is an entity within a setting -- a location, character, timeline, faction, item, or any other category the producer tracks. A concept's identity is its full path under `src/`; there are no separate IDs, slugs, or keys.

## Planes

Every concept ships as one or more co-located documents (planes), distinguished by file suffix. The suffix is the plane's identity.

| Suffix | Plane | Contents|
|--------|-------|---------|
| `concept.md`   | **source**  | Canonical text for the in-universe concept. |
| `concept.d.md` | **design**  | **D**esign document. Authorial rationale for how the concept is presented -- the idea, tropes, design decisions, character/environment/narrative design notes, philosophy, color theory, symbolism. Exposed deliberately as part of openness: the index shows its own work. |
| `concept.r.md`   | **research**    | **R**esearch document. Material that informs a concept but is not part of its presentation: comparative case studies, design tracking, work-in-progress notes. |

The source plane is required; the design and research planes are optional but encouraged -- the design plane is what makes a bundle open rather than merely published, while the research plane holds working material that a producer may keep internal.

Producers MAY add further custom planes with their own suffixes. All planes live in the same repository, so exposure is decided at publishing time -- which planes a distribution includes -- not by file location.

## Layout

```
src/
  folder-of-concept-name/ - folder for parent concept
    concept-name.md - source of same name
    concept-name.d.md
    concept-name.r.md
    folder-of-concept2-name/
      concept2-name.md
      ...
```

Concepts nest freely under one another; a sub-concept is just another folder of the same shape.

1. File names SHOULD NOT contain spaces; prefer dashes (`-`), which minimize usage of the SHIFT key.
2. Dots (`.`) are used as a separator of files' logical blocks.
3. The `.d.md` suffix nomenclature is designed to be as short as possible while stating its purpose, reminiscent of header (`.h`) files of C language.
4. The `.r.md` suffix follows the same nomenclature and marks research material that informs a concept but is not part of its presentation.
5. Concept names -- folders and file basenames -- MUST be lowercase; proper capitalization of proper nouns belongs in the document's H1 heading, which no path or link references.
6. Concept file names MUST be unique across the bundle: two concepts must not share a basename, so that bare-name references remain unambiguous.

An entry point is left to each project and its tooling -- e.g., the repository README links into the corpus, or the wiki root carries its own `README.md`. No specific convention is required.

## Linking

Concepts link to one another with standard markdown links whose paths are **relative to the linking file's directory** -- e.g. from `src/technology/first-concept.md`, a sibling is `[second-concept](second-concept.md)` and an article in another top-level folder is `[third-concept](./../locations/third-concept.md)`.

File-relative links are the intent: they resolve in any editor with no configuration, survive opening a subfolder alone, and need no build step.

Link management is offloaded to local tooling rather than done by hand. Tools that author or edit a bundle MUST compute file-relative paths (editors do this via markdown path autocomplete) and MUST maintain them on move and rename -- find every reference to the old filename and rewrite it. The stored form is always file-relative; no canonical or root-absolute dialect exists in source, so links never need transforming at distribution time.

Broken (dead) links are allowed in a conformant bundle; resolving link rot is part of local tooling's job, alongside maintaining relative paths. Link fragments (anchors) are optional and their resolution -- which varies across renderers -- is likewise left to tooling.

For readability, a team may adopt link notation conventions that omit redundant relative segments -- e.g., writing `[second-concept](second-concept.md)` instead of `[second-concept](./second-concept.md)`, or using bare concept names that local tooling expands to full file-relative paths before they reach the corpus. Such conventions are team-local and optional; whatever form is used in authoring, the stored form must resolve unambiguously relative to the linking file.

## Conformance

A bundle is OpenChamber-conformant when:

- every concept has a **source** plane (`concept.md`);
- every link references its target file relative to the linking file, optionally followed by a fragment (anchor);
- concept file names are unique across the bundle.

Broken links do not affect conformance; resolving them is left to local tooling.

Additional planes, body structure, and optional agent skills are left to the producer -- the format fixes the interoperability surface, not the content model. Those may be defined in AGENTS.md if one is present.
