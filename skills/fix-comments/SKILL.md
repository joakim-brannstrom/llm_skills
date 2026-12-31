---
name: fix-comments
description: >-
  Clean up, condense and fix source comments: drop redundant, outdated,
  temporal and plan-artifact comments; rewrite doc comments as the caller
  contract. Use when asked to fix, clean or review comments. Triggers on:
  fix comments, clean comments, remove comments, comment cleanup, redundant
  comments, outdated comments, doc comments, docstrings, plan artifact
  references, temporal comments.
version: 1.7.1
---

# Fix Comments Skill

Comments explain **why** and **what's non-obvious**, not **what** the code
does. A doc comment is the API contract for the caller: purpose, parameters,
return value, failure modes - not how the body works. Self-documenting code
needs no comment.

## When to Use

Use when asked to clean up, condense or fix comments, review comment quality,
or strip plan artifacts from comments, test strings or docs.

## Rules

Classify each comment KEEP, REMOVE, REWRITE, or UNSURE. Enforce the style and
decision rules in `references/decision-rules.md`. Core rules:

- **Contract, not implementation**: doc comments give the caller contract
  (purpose, `Params:`, `Returns:`, failures) in the language's doc syntax -
  not the body's steps, a restated signature, or other functions' internals.
  Formats: `references/doc-comments.md`; D ddoc: `references/ddoc.md`.
- **No history**: comments describe today's code - no "now", "no longer",
  "used to", no task/phase/decision/requirement IDs; plan artifacts are
  ephemeral (`references/plan-artifacts.md`).
- **Remove noise**: obvious restatements, section banners, line-number refs.
- **Keep signal**: the non-obvious why, invariants, hazards, contracts.
- **Scope**: all comment forms (doc comments included - not protected),
  unittest comments and descriptive strings, markdown docs. Identifiers and
  non-descriptive strings are out of scope - list them in the report.
- **Diff-scoped passes**: scope is the lines added vs a base commit - base
  lines keep their style; added comment blocks over 5 lines compress to 5.
- **Tests**: a unittest string rewrite may need a minimal test rewrite (same
  assertions, values, coverage). A comment-only change still needs a rebuild
  plus the full test run.

## Workflow

Checkpointed per-file loop; only on-disk state (todo, edits, report)
survives compression. Details: `references/workflow.md`.

1. **Discovery** - list target files, write the todo list to disk. Do not read file contents.
2. **Per-file loop** - read one file, classify tersely, edit (verify after every edit), verify, mark DONE in the todo, append the report section to disk, drop the file.
3. **Report** - present the on-disk report, clean up scratch files.

## Special Cases

- **D ddoc**: `Example:`/`Examples:` are compiled tests - don't change what
  they verify; `Copyright:`/`License:`/`Authors:` kept.
- **Outdated comments**: update to match the code, don't just remove.
- **Unit tests**: keep purpose descriptions and limitation notes.

## Anti-Patterns

- **Over-removal**: good comments add signal - don't strip all comments.
- **Doc comments are not untouchable**: docs-generation is not a keep-reason.
- **Implementation narration in a doc comment**: the body's steps are not the API.
- **Silent test changes** or skipping verification on comment-only edits.
- **Working from a summary**: after a compression, re-read the skill's rules
  instead of a notes file - a summary keeps only what a grep can check.
- **Cap as target**: the 5-line cap is a ceiling, not a length - a comment
  stays 1-2 lines unless it carries distinct facts. Zero scanner hits is
  not "comments fixed".

## References

- Decision rules and style: `references/decision-rules.md`
- Workflow: `references/workflow.md`
- Language doc comments: `references/doc-comments.md`
- D ddoc: `references/ddoc.md`
- Plan artifacts: `references/plan-artifacts.md`
- Scripts: `scripts/README.md`
