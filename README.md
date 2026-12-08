# Portable Ask Skill

An explicit, read-only Ask Mode skill for Codex.

Use it when you want Codex to answer a question, inspect evidence, compare options, or verify a technical claim without modifying anything.

## Usage

Invoke the skill explicitly for each request:

```text
$ask Does this library support feature A in version 3?
```

The skill does not activate automatically and does not add a native `/ask` slash command. In Codex, `$ask` is the supported explicit skill invocation.

## What it does

- Answers questions about code, products, APIs, documentation, technology, and general topics.
- Uses local inspection, first-party documentation, or current research when the context requires validation.
- Distinguishes verified facts, inferences, recommendations, and unknowns.
- Reports sources, versions, prerequisites, compatibility limits, and conflicting evidence.
- Gives an alert and stops before any requested mutation.

## What it never does

Ask Mode never edits files, applies patches, installs dependencies, changes Git, modifies configuration, sends messages, updates external systems, or performs other write actions.

The skill is an instruction-level boundary. For a technical read-only boundary, also run Codex with its read-only permission or sandbox setting.

## Installation from GitHub

The recommended installation path is to ask Codex's built-in installer to fetch this repository:

```text
$skill-installer Install the Codex skill from https://github.com/farchart/portable-ask-skill and place it under the skill name ask.
```

The installer copies the skill into the user-level Codex skills directory. Restart Codex if `$ask` does not appear afterward.

## Manual installation

If the installer is unavailable, install the `ask` folder in a user-level Codex skills directory. The exact directory depends on the Codex surface and version. The current Windows setup used for development is:

```text
C:\Users\<user>\.codex\skills\ask
```

After installation, restart Codex if `$ask` does not appear in skill discovery.

## Examples

```text
$ask Why does this component rerender so often?
```

```text
$ask Verify whether technology A supports platform B and cite the official documentation.
```

```text
$ask Please fix the failing test.
```

The last request produces a read-only alert and an explanation of the likely fix, but it does not edit or run a change.
