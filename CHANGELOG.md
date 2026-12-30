# Changelog

## Unreleased

- Install pinned, repository-local OpenSpec tooling and workflow skills. Add current-behavior baseline specs, a source inventory and a workflow for planning, implementation and ongoing spec maintenance, with coverage gaps recorded explicitly.
- Upgrade the OpenSpec CLI to 2.3.0, which brings cross-spawn 7.1.2 and resolves GHSA-m6qr-m48x-3xhh, GHSA-ghv9-86vm-4v8m and GHSA-w3gc-668g-rf8f. The development Node pin moves to 22.23.5 because OpenSpec 2.x requires Node 22.20 or newer.
- Override OpenSpec's `skills` dependency from 1.9.0 to 1.13.1, which depends on tar 8 itself, and drop the exact tar 8.1.7 pin. tar now resolves to 8.2.3, which resolves GHSA-4fq2-59rh-c7cw and GHSA-q375-c72j-q2hj. Generated OpenSpec skills are unchanged.

## 0.1.1

- Maintenance release to verify signed in-app updates from the first public release.
- Retains the same pet behavior, saved collection and settings.

## 0.1.0

- First public GPL-3.0-or-later release for Apple Silicon and macOS 14 or newer.
- Developer ID signed, Apple-notarized app with a drag-to-Applications installer.
- Native signed application updates and a Check for Updates menu command.
- Separate Pookie Dev app, settings, control sockets and shortcuts.
- Procedural pets, saved collection, settings, desktop interactions and local CLI.
