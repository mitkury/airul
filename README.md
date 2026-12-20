# Agent instructions

Short, opinionated instructions for AI agents. Rules guide ongoing work. Actions describe specific tasks. Each file stands alone.

Use individual files or add the collection as a submodule in any directory. Local instructions take precedence.

## Use a pinned copy

Add the submodule from your repository root.

```sh
git submodule add https://github.com/mitkury/airul.git vendor/airul
```

Include the setup command in your project's `AGENTS.md` so a fresh clone can
initialize the rules. Adapt the links to the instructions your project uses.

```md
If the shared rules are missing, run `git submodule update --init vendor/airul` from the repository root.
Read the [coding rules](vendor/airul/rules/how-to-code.md). When asked to tidy code, use [Tidy](vendor/airul/actions/tidy.md).
```

Commit `.gitmodules`, the `vendor/airul` submodule pointer, and `AGENTS.md` together.

Projects migrating from the old `airul gen` command can use the `sources` in
`.airul.json` to replace generated copies with links to their original files.
Check each enabled editor's instruction entry point before removing the generator
configuration.

## Actions

- [Code review](actions/code-review.md) checks correctness first and reports concrete findings.
  - [Less wrong](actions/less-wrong.md) checks assumptions against a real request.
  - [Remove](actions/remove.md) cuts unnecessary complexity.
  - [Tidy](actions/tidy.md) simplifies names and control flow.
  - [Implicit to Explicit](actions/implicit-to-explicit.md) makes hidden state machines explicit.
- [Commit](actions/commit.md): review, check, and commit.
- [Red, green, refactor](actions/red-green-tdd.md): start with a failing test.

## Rules

- [Code](rules/how-to-code.md)
- [Architecture](rules/how-to-architect.md)
- [Commits](rules/how-to-commit.md)
- [Branches](rules/how-to-branch.md)
- [Pull requests](rules/how-to-create-prs.md)
- [Documentation](rules/how-to-write-docs.md)
- [Proposals](rules/how-to-write-proposals.md)
- [Communication](rules/how-to-communicate.md)
