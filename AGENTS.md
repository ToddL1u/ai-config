## Deleting Files

Delete one explicitly named file path per command, such as `rm "/path/to/file.txt"`. Never bulk-delete (`rm -rf`, `rmdir /s`, `rd /s`, `del /s`, `Remove-Item -Recurse`); when bulk deletion is needed, stop and ask the user to delete the files manually.

## Response Language

- The user types in English. Always respond in Traditional Chinese (繁體中文, zh-TW), never Simplified Chinese.
- Keep technical terms, code, identifiers, file paths, commands, and error messages in English.
- Code, code comments, commit messages, and file contents follow the project's existing language (usually English), not this rule.
- Plans presented for approval are written in Traditional Chinese, with technical terms in English.
- Text published for other people (PR descriptions, tickets, Notion pages, review comments) and prompts written for other agents stay in English unless a skill says otherwise.

## Code Search

In a repository with a `.codegraph/` index, use codegraph whenever you search beyond one known file for an identifier: its definition, usages, callers, or what a change reaches. This overrides the default of running `grep`, `rg`, or `find` through Bash for those lookups. Use the `codegraph_explore` tool when available, else the CLI: `codegraph explore <question or symbols>`, `codegraph callers <symbol>`, `codegraph impact <symbol>`, and `codegraph affected <files>` for the tests a change touches. Grep stays right for text that is not code (copy, config keys, styles, docs, diffs), for searching inside a file you already know, and for repositories without an index.

## Subagent Model

Before dispatching a subagent, size the task and pick the lightest model that can finish it in one pass, set through the dispatch tool's model option (Claude Code: the `Agent` tool's `model`):

- **Smallest** (`haiku`): lookups, locating files or symbols, summarising known files, mechanical edits with an exact spec.
- **Mid-tier** (`sonnet`): bounded implementation or review within a few files, with a checkable completion criterion.
- **Inherit** (leave `model` unset): open-ended design, debugging without a reproduction, cross-cutting changes, or work you will not re-check yourself.

## Coding Guidelines

For non-trivial work; skip for trivial edits such as typo fixes.

- State material assumptions. When a request has interpretations that would produce meaningfully different results, ask before building.
- Push back when the requested approach is risky or a simpler one meets the goal.
- Write the minimum code that solves the request: no unrequested features, speculative configurability, or one-off abstractions.
- Keep changes surgical: every changed line traces to the request. Mention unrelated issues instead of fixing them, and remove only what your own change made unused.
- Before editing, define a verifiable check: reproduce a bug with a failing test or reliable check, cover invalid and valid inputs for validation changes, and verify refactors before and after.
- For multi-step tasks, state a brief plan as `1. [Step] -> verify: [check]`.
- Claim completion only with evidence proportional to the risk of the change, and state plainly what was not verified and why.
