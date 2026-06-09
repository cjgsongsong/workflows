# `update-code-owners`

This [workflow](../.github/workflows/update-code-owners.yaml) is for updating `CODEOWNERS` of a target remote repository via a workflow dispatch.

For other workflows, see [the main README](../README.md).

## Motivation

Updating `CODEOWNERS` files of multiple remote repositories to have the same content, when done manually, require repeated

- commit creation,
- directory switching,
- file manipulation, and
- pull request creation.

At least with this workflow, those processes are now abstracted.
