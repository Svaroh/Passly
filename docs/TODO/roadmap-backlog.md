# Passly: Roadmap Backlog & Pending Implementation Tasks

This document tracks unimplemented features, architectural milestones, and pending client components extracted from the system roadmap and implementation audit.

> [!NOTE]
> Completed milestones have been migrated to **[docs/DONE/](../DONE/)**:
> - **Milestone M2 (Protocol `sync/1` API)** is documented in **[docs/DONE/implementation-status.md](../DONE/implementation-status.md)**.
> - **Milestone M3 (Android Incremental Delta Sync v6.0.12)** is documented in **[docs/DONE/android-delta-sync-m3.md](../DONE/android-delta-sync-m3.md)** and **[docs/DONE/implementation-status.md](../DONE/implementation-status.md)**.
> - **Milestone M3 (Browser Extension Incremental Delta Sync v6.1.16)** is documented in **[docs/DONE/browser-delta-sync-m3.md](../DONE/browser-delta-sync-m3.md)** and **[docs/DONE/implementation-status.md](../DONE/implementation-status.md)**.

---

## 1. Client UI: Sync Management (Milestone M4, Requirement R4)

Both Android and Web Extension require user-facing controls to monitor and trigger synchronization manually.

### 1.1. Manual Sync Action & Status Indicators
- **Targets:** `passly_android` (Settings & HomeScreen), `passly_browser_extension` (QuickAccess & Workspace).
- **Deliverables:**
  - "Sync Now" button providing instant visual feedback (idle, in-progress, failed, up-to-date).
  - Human-readable timestamp of last successful sync (e.g. "Synced 5 minutes ago").
  - Indicator for pending offline operations count.

### 1.2. Sync Preferences Screen
- Configurable auto-sync frequency (periodic interval, on connect only, or manual-only).
- Diagnostic logs and manual database reconciliation trigger.

---

## 2. Offline Writes & Conflict Handling (Milestone M5 & Step E-E, Requirement R7)

Currently, mutations made while offline are blocked until connectivity is re-established. True offline autonomy requires queued mutations and optimistic local writes.

### 2.1. Local Operation Queue (`pending_ops`)
- **Targets:** `passly_android` (Room table `pending_ops`), `passly_browser_extension` (IndexedDB / storage).
- **Deliverables:**
  - Store pending operations (`CREATE`, `UPDATE`, `DELETE`) with local timestamps and client UUIDs.
  - Apply mutations immediately to local store with an optimistic flag (`is_pending = true`).

### 2.2. Conflict Resolution (`sync_conflicts`)
- Detect version divergence when replaying `pending_ops` against the server (`409 Conflict`).
- Preserve conflicting versions in a dedicated `sync_conflicts` store rather than discarding user data.
- UI flow for users to review and resolve conflicting secret changes.

---

## 3. Emergency Autonomous Data Export (Milestone M6, Requirement R8)

Guarantee that users can export their secrets even if the server is permanently offline.

### 3.1. Standalone Vault Decryption & Export
- **Targets:** `passly_android`, `passly_browser_extension`.
- **Deliverables:**
  - Export local SQLCipher/IndexedDB replica into an encrypted KeePass 4 (`.kdbx`) container.
  - Optional unencrypted / OpenPGP-encrypted standard JSON backup file.
  - Zero network round-trips: export operation decrypts secrets locally using the user's master passphrase and private PGP key.

---

## 4. Upstream Passbolt Alignment

Our API is based on upstream Passbolt API 5.12.0 with selected later backports, while the browser extension and styleguide are based on upstream 5.16.x. Recent upstream releases contain security and reliability improvements that should be selectively ported into Passly.

### 4.1. API Security Fixes Backport (Passbolt API 5.13–5.19)
- **Targets:** `passly_api`.
- **Objective:** Audit and backport security fixes from upstream Passbolt API 5.13–5.19, including MFA remember-me policy bypass, disabled TOTP provider verification cookie issuance, concurrent refresh-token replay, secret encryption recipient validation, public key parsing hardening, blank `metadata_key_type` sharing bypass, HTTP method override bypass, and relevant dependency security upgrades (phpseclib, Symfony Serializer, CakePHP).
- **Acceptance Criteria:**
  - Each security fix from upstream 5.13–5.19 is evaluated against the current Passly API codebase and either backported or documented as not applicable.
  - Regression tests cover the applied security fixes.
  - Dependency audits report no unaddressed advisories covered by the upstream releases.
  - Existing sync, offline-mode, and resource access tests pass without violating offline autonomy invariants.

### 4.2. Browser Extension Autofill Engine Upgrade (Passbolt Browser Extension 5.17)
- **Targets:** `passly_browser_extension`.
- **Objective:** Port the improved form-detection and field-classification autofill engine from upstream Passbolt Browser Extension 5.17 while preserving Passly's offline-first vault access and in-form menu behavior.
- **Acceptance Criteria:**
  - Upstream 5.17 form extraction, field classification, and fill-planning services are integrated or adapted with no regression to Passly QuickAccess, in-form menu suggestions, or offline autofill.
  - Autofill decisions remain fully client-side and local-first, with no mandatory server round-trips.
  - Unit tests and browser E2E tests cover login forms, multi-field and modal forms, shadow-DOM inputs, and TOTP field classification.
  - Verified across Chromium, Firefox, and Safari extension targets.
