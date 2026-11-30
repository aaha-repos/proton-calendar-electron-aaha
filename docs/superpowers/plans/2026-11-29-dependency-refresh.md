# Dependency Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Apply the approved dependency audit recommendations and verify install, test, packaging, and Fedora RPM behavior.

**Architecture:** Keep exact release pins in `package.json` and workflows, synchronize Node with its bundled npm, and use `npm ci` against a committed lockfile. Stage the Electron 44 patch before testing Electron 45; validate RPM, Flatpak, and AppImage outputs before selecting the final runtime. Add a Fedora 45 RPM installation check without treating container execution as KDE desktop acceptance.

**Tech Stack:** Node.js 24, npm 11, Electron, electron-builder, Flatpak, RPM, GitHub Actions.

**Spec:** [2026-11-29 upstream dependency audit](../../upstream-dependency-status-2026-11-29.md).

## Global Constraints

- Keep the release tag/signature and eight-asset contract intact.
- Keep Flatpak Platform/SDK/BaseApp 26.08 and the current Action SHAs unless verification reveals a blocker.
- Preserve hardened fuses, launcher sandbox policy, and x86_64 package identities.
- Treat `electron` as a shipped runtime even though npm declares it in `devDependencies`.
- Keep historical validation records distinguishable from new results.

## Review Focus

- A clean install on Node 24.22.3/npm 11.19.1 must pass with `engine-strict=true`.
- Upgraded Electron must still enforce window navigation and permission policy.
- Every package must retain the expected identity, manifests, fuses, and sandbox launcher.
- The Fedora container job must install the actual built RPM with DNF and report its limited scope honestly.
- Current npm audit results must distinguish affected package entries from distinct advisories.

---

### Task 1: Synchronize build runtime and npm

**Files:** `package.json`, `package-lock.json`, `.node-version`, `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `templates/app-release.yml`, `README.md`, `CONTRIBUTING.md`.

- [x] Record the existing `npm ci --dry-run --ignore-scripts --no-audit --no-fund` `EBADENGINE` failure on Node 24.22.3/npm 11.19.1.
- [x] Set Node 24.22.3 and npm 11.19.1 consistently, including the lockfile root metadata and generated-app release template.
- [x] Run `npm ci`, `npm run check`, and `npm test`; confirm the strict-engine install works.

### Task 2: Refresh the supported Electron 44 line

**Files:** `package.json`, `package-lock.json`.

- [x] Pin Electron 44.11.6 and regenerate the lockfile.
- [x] Run project checks and tests, then inspect the downloaded Electron version and embedded Node.
- [x] Build and inspect RPM and AppImage at 44.11.6; the final 45.5.0 build exercised all three formats.

### Task 3: Refresh compatible build dependencies

**Files:** `package.json`, `package-lock.json`.

- [x] Update `fast-uri` to 3.1.9 through its existing compatible range and verify the audit delta.
- [x] Pin electron-builder 26.18.1 explicitly and regenerate the lockfile.
- [x] Run `npm ci`, checks, tests, `npm audit --audit-level=high`, and packaging verification; document any remaining `minimatch` and deprecated transitives.

### Task 4: Trial the current stable Electron major

**Files:** `package.json`, `package-lock.json`.

- [x] Pin Electron 45.5.0 separately and inspect its migration notes against this app's APIs.
- [x] Run the complete project suite and actual package/fuse/sandbox checks; keep the newer major only if evidence supports it.

### Task 5: Validate Fedora 45 RPM installation

**Files:** `.github/workflows/fedora-rpm.yml` or another focused CI workflow, plus supporting documentation only if needed.

- [x] Add a Fedora 45 check that installs the produced RPM with DNF and inspects package/launcher identity.
- [x] Validate workflow syntax; local Podman was unavailable, so exercise DNF and RPM checks in a disposable Fedora 45 installroot.
- [x] Keep KDE Wayland signed-in GUI acceptance as an explicit host/VM check.

### Task 6: Reconcile documentation and review

**Files:** `DEPENDENCIES.md`, `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, and a new dated validation record if packaging is exercised.

- [x] Update current pin and audit guidance without rewriting historical release evidence.
- [x] Review the full diff for generated-app parity, lockfile integrity, release invariants, and unintended files.
- [x] Re-run final install, project tests, audit gate, and all feasible packaging checks; record precise gaps.
