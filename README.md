# CoZet

A shared budgeting app for couples, roommates, and families. Members join a joint account, log spending against budgets, split expenses, and settle up, with every change synced in real time.

> **Source is private.** CoZet is being prepared for commercial release, so this repository is a showcase: what the app does, how it is built, and the engineering problems behind it.

<!-- TODO: add 3-4 screenshots or a short demo GIF here (overview, split dialog, settlement panel, calendar) -->

## What it does

- **Joint accounts with members.** Invite people by link, accept from an in-app invitation inbox, and manage members per account.
- **Budgets and categories at the account level**, with weekly, monthly, or yearly reset periods and per-period snapshots.
- **Expense splitting and settlement.** Split a transaction equally or by custom amounts, see who owes whom, and record settlements.
- **Recurring bills and income**, a continuous-scroll calendar, analytics charts, and a monthly report.
- **Receipts.** Attach receipt photos to transactions.
- **Push notifications** when a split or settlement involves you.
- **CSV export**, English and Korean localization, and locale-aware currency formatting.
- **Sign in** with Google, Apple, or email.

## Tech stack

| Layer | Tools |
|---|---|
| App | Flutter, Dart, Riverpod with Flutter Hooks, fl_chart |
| Backend | Firebase Auth, Cloud Firestore, Cloud Storage, Cloud Messaging, Analytics |
| Server logic | Cloud Functions in TypeScript (Firestore triggers) |
| Web | Firebase Hosting for the invitation landing page and deep links |
| Platforms | iOS, Android |

## Architecture

```mermaid
flowchart LR
  UI[Pages and widgets] --> VM[ViewModels, Riverpod]
  VM --> R[Repository interfaces]
  R --> FS[(Cloud Firestore)]
  R --> ST[(Cloud Storage)]
  FS -->|split or settlement written| CF[Cloud Functions]
  CF --> FCM[Cloud Messaging]
  FCM --> UI
  L[Invite link] --> H[Hosting landing page] --> DL[Deep link service] --> UI
```

The app follows MVVM. Pages and widgets only render. ViewModels hold business logic as Riverpod providers. All data access goes through repository interfaces, each with a Firestore implementation, so the UI never touches Firestore directly.

## Engineering highlights

**Migrated the data layer from SQLite to Firestore.** The app started as a single-user, local SQLite app. Because data access already sat behind repository interfaces, the move to a multi-user Firestore model replaced the implementations without rewriting the UI or ViewModels.

**Security rules scoped by account membership.** Roughly 300 lines of Firestore rules restrict every read and write to members of the owning account, covering accounts, invitations, transactions, splits, budgets, categories, and settlements. The rules are tested against the Firebase emulator, not just reviewed by eye.

**Settlement math without N+1 reads.** Net balances between members are computed directly from split records using a collection group query, filtered by both debtor and creditor. This keeps pair-wise settlement correct in accounts with three or more members and avoids loading each parent transaction.

**Server-side notifications.** Firestore triggers in Cloud Functions detect split and settlement changes, look up the affected members' device tokens, sanitize user-entered text, and send the push. Clients never send notifications to each other directly.

**Hardened deep links.** Invitation links are validated before the app acts on them, so a malformed or malicious link cannot drive the app into an unintended state.

**Spec-driven development.** Around 45 feature specifications (requirements plus scenarios) describe behavior such as period calculation, settlement, invitations, and recurring bills. Changes are proposed against the specs first, then implemented.

## Testing

- 35 emulator-based tests for Firestore rules, Storage rules, and notification triggers.
- Dart unit tests for period calculation, currency formatting, and stored-document parsing.

## Status

Version 1.2.0. About 30K lines of Dart across 168 commits since October 2025.

<!-- TODO: add App Store / Google Play links once the listing is public -->
