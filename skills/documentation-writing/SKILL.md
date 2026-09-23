---
name: documentation-writing
description: Rules for writing and editing project documentation (READMEs, runbooks, how-tos, ADRs, design docs). Use when creating, rewriting, trimming, or reviewing any project doc, or when asked to "document" a project or change. Not for instruction or config markdown (CLAUDE.md, AGENTS.md, files under .claude/, .cursor/, .github/). Enforces current-state content, no history or status narration, and a split between current-state docs and plans.
---

# Documentation writing

Docs describe the project as it is now. They give a future maintainer the
decisions, the reasons behind them, and the facts needed to work on it.

Not for instruction or config markdown: `CLAUDE.md`, `AGENTS.md`, or files
under `.claude/`, `.cursor/`, `.github/`, or similar. Those are directives,
not docs.

## Modes

- **Create or rewrite:** follow the full workflow below.
- **Edit:** change only what was asked. Apply the rules to the text you
  touch. Report other problems you notice instead of fixing them.
- **Review:** do not edit files unless asked. Report each finding as
  `file:line`, the rule it breaks, and the fix.

## Locations

Use the project's existing docs location and plans location if they exist.
If the project has no location for the doc you need to write, ask the user
where it goes. Do not create one without asking.

## Workflow

1. **Pick the reader and task.** Decide who reads the doc (new contributor,
   operator, end user) and what they need to do. Write for that reader only.
2. **Pick one doc type.** Each file is a how-to guide, reference, explanation,
   or tutorial (Diátaxis). Do not mix them. Exception: a README can combine a
   short overview, quick start, and links to the other docs.
3. **Draft** using the rules below.
4. **Verify** with the checklist at the end.

## Content

Write what is true and why. Leave out anything that does not help a
maintainer work on the project today.

**Cut:**

- Build and migration history: "scaffolded with...", "moved from X to Y",
  "schema unchanged", dated logs, "was tried and changed".
- Old-version and deprecation notes, such as an API deprecated in an earlier
  release.
- Config and tooling choices a reader can see in the file. Document only the
  non-obvious reason.
- Authoring conventions for tooling. For a Taskfile, Makefile, or CI file,
  list the commands a maintainer runs, not how the file is written.
- Comment on, justification of, or validation of the content the project
  handles. Document the structure and schema, not the data.
- Rationale clauses that restate the obvious. If one fact makes the reason
  clear, stop.

**Keep history only** when it explains a non-obvious present detail, such as a
failed approach that justifies a constraint. Put it next to the detail it
explains, in one or two sentences. Put abandoned experiments that explain
nothing current in the plans location.

## Wording

| Avoid | Instead |
|---|---|
| Version labels ("v1") on an unversioned project | Drop the label |
| Phase or status words: "for now", "later", "deferred", "pre-build", "Last updated" | State what is true, or move it to the roadmap |
| Process narration: "confirmed by the user", "I tested", "we found" | State the finding |
| Comparing to other repos, teams, or their conventions ("no need to match the surrounding AWS/Terraform repos") | Describe the project alone ("a standard Hugo project"). Links to a canonical doc in another repo are fine |
| Copying values that drift (a color hex, a limit) | Point to the source of truth (a CSS variable, a config file) |

## Style

- **Use consistent terms.** Pick one name per concept and use it everywhere.
- **Active voice, present tense, second person** for instructions.
- **Short sentences and paragraphs.** One idea each.
- **Descriptive headings and link text.** Write "See print-fidelity.md", not
  "click here". Headings should let a reader scan to the answer.
- **Use lists for parallel items, tables for comparisons, prose for reasoning.**
- **Define acronyms and jargon on first use**, or link to a glossary.
- **Explain why, not just what**, for decisions and constraints. Skip the why
  when it is obvious.
- **Avoid marketing language and filler.** Cut "simply", "just", "easy",
  "powerful", "robust".

## Structure

- **Lead with the answer.** The first paragraph says what the doc is for and
  the most common action.
- **Split current state from plans.** Keep active docs in the project's docs
  location. Keep future work, deferred ideas, and abandoned experiments in a
  separate plans location.
- **One home per decision.** Merge overlapping bullets. Do not repeat the same
  scope list in two places.
- **Add a short index** when the docs location has 3 or more docs. The index
  links each doc with one line on what it covers.
- **No status checklists.** Do not leave checked-off task lists in docs.

## Task docs (how-tos and runbooks)

- **Prerequisites first.** List required tools, versions, access, and
  starting state before step 1.
- **Numbered steps, one action each.** State the expected result after steps
  that can fail silently.
- **Copy-pasteable commands.** Use fenced code blocks with a language tag. Do
  not include prompt characters (`$`). Make placeholders visibly placeholders
  (`<bucket-name>`).
- **Show expected output** for commands where the result confirms success.
- **Include failure modes.** Give the error text and the fix for the problems
  readers hit most.

## Accuracy

- **Examples must be runnable.** In create, rewrite, or review mode, test the
  example commands and code snippets. In edit mode, test only the examples you
  changed, and only when a quick check is enough. Do not set up complex
  environments to re-verify untouched examples.
- **Single source of truth.** Link to the canonical doc instead of copying it.
  Duplicated text drifts.
- **Use real names.** Match file paths, flags, and identifiers exactly as they
  appear in the code, in code formatting.
- **State assumptions and limits.** Say what the doc does not cover, and what
  it assumes (OS, versions, permissions).
- **Do not document unbuilt features as present.** Put planned work in the
  plans location.

## Maintenance

- **Keep docs next to the code** they describe, and change them in the same
  commit as the code.
- **Name the update trigger** for docs that go stale: the code or config change
  that should prompt an update.
- **Don't embed secrets, internal hostnames, or personal data** in examples.
- **Use stable anchors and relative links** so renames and moves don't break
  references.

## Before finishing

- Check claims against the code and config. Fix stale paths, filenames, and
  numbers.
- Make sure every relative link points to a file and section that exists.
- Re-read each line and ask: would a maintainer six months from now need this?
  If not, cut it.
