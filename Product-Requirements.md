# Product Requirements

## Problem

Most app-level network blockers either block everything or require a VPN subscription/server. Anglerfish lets a user cut internet access for a hand-picked set of apps (ads, trackers, noisy background apps) while everything else on the phone — including the rest of the internet — works normally.

## Core user stories (all shipped in v1)

1. **Browse and select apps to block** — see every launchable app on the phone (icon + name) and mark any subset of them as blocked.
2. **One-tap Activate/Deactivate** — a single control that instantly cuts internet for every selected app, and instantly restores it when turned off. This is the core value of the product.
3. **Persistence** — selections and active/inactive state survive closing the app, background process death, and OS restarts of the background service.
4. **Visible indicator while active** — a persistent, always-visible notification while blocking is running, both for Android's requirements and for user trust/transparency.

Implemented across [issues #1-#7](https://github.com/TomasGC/Anglerfish/issues?q=is%3Aissue) — see [[Architecture]] for the module-by-module breakdown; the four user stories above don't map one-to-one onto individual issues (e.g. persistence spans #3's repository and #6's ViewModel).

## Explicitly out of scope (v1)

- No DNS-based domain/ad filtering — this is full internet cutoff for selected apps only, not content filtering.
- No account, no server, no cloud sync — 100% local to the device.
- No scheduling (e.g. "block from 9-5").
- No per-app granularity beyond on/off (e.g. no "block mobile data only, allow Wi-Fi").
- No recovery of blocking state after a full device reboot — user must reactivate manually after a reboot.
- No search/filter/categories/bulk-select on the app list.

## Key product decision: live-edit behavior

If the user changes their app selection *while blocking is already active*, Anglerfish automatically restarts the block with the new selection (rather than requiring the user to manually deactivate and reactivate). This favors correctness and a simpler mental model ("the switch always reflects your current selection") over minimizing internal implementation complexity. The tradeoff is a brief (sub-second) reconnect blip for apps that were already blocked — apps not previously blocked are unaffected.
