# CLAUDE.md

Guidance for an agent editing this repository.

## What this repository is

An [Agent Skill](https://agentskills.io) package: markdown only, nothing here executes. It runs a meeting
of the board advisors of a small Polish limited company: roles chosen for the topic analyse one decision
in isolation, a critic attacks the result, and the board gets a synthesis and a record in `decyzje/`. The
paths in `SKILL.md` and `references/` describe the company's own management repository, never this one.

The skill follows the sowa.sh standard (`https://sowa.sh/docs/standards`). It is one of twelve board
advisor skills (`cfo-advisor`, `accounting-advisor`, `tax-advisor`, `legal-advisor`, `growth-advisor`,
`sales-advisor`, `fundraising-advisor`, `partners-advisor`, `document-manager`, `board-secretary`,
`board-meeting`, `board-weekly-report`), each in its own repository. It was generalized from a private
skill used in one company; `references/provenance.md` says what was kept and what was added.

## Structure

- `SKILL.md`: the entry point, loaded whole, kept between 2,000 and 4,000 tokens (characters / 4).
- `references/`: one topic per file. `protokol.md` is shared by the whole family and is byte-identical
  in all twelve repositories. `szablon-decyzji.md` is the template of the decision record.
- `evals/prompts.md`: Polish prompts with the expected answer below the frontmatter.
- `README.md`, `CHANGELOG.md`, `LICENSE`.

## Editing conventions

- **The skill's text is Polish; section headings the catalog reads stay English**: `When to use`,
  `When NOT to use`, `Hard rules`, `Quick start`, `Sources`, and in `README.md` `What's inside`,
  `Requirements`, `Not this` and the heading containing `non-negotiables`. This file is English.
- **No company data.** No company, person, client, bank or account names, and no real amounts or
  decision file names. The joint-representation threshold comes from the host's `company-context.md`.
- **`protokol.md` changes in all twelve repositories or in none.** Role IDs, confidence tags, the answer
  format, the Stanowisko format and the consultation block are the family's shared contract.
- **The role prompt and the decision template are file templates.** The role prompt is sent to every
  role unchanged apart from the substituted values; the template's field names are read by
  `board-secretary` and `board-weekly-report`.
- **Do not soften isolation, the critic or the human decision.** Roles never see each other's
  positions, the critic never summarises, and only a person changes a decision's status.
- **The role table matches `protokol.md`.** A role added or renamed there changes the selection table
  here.
- **No legal claim without the act, the article and the date**, confirmed by the author in the source.
  The skill currently cites none.
- **Hard rules and non-negotiables move together**: the same rules, in the same order, in `SKILL.md` and
  `README.md`, and the count in the README heading matches.
- **Keep the tables in sync** with `references/`: the reference directory in `SKILL.md` and the file
  table in `README.md`.
- **The description stays under 1536 characters.**
- **A prompt with recorded results is never reworded**; add a new one.
- **No claim of use the ledger does not back.**
- Commits follow Conventional Commits, in English, with no AI attribution.
