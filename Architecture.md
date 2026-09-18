# Architecture

## The core mechanic

Android's `VpnService.Builder().establish()` creates a virtual network interface scoped to specific apps via `addAllowedApplication(packageName)`. Anglerfish calls this once per currently-selected package, so the tunnel covers exactly the user's chosen app set. Every packet read from the interface is discarded and nothing is ever written back — the app's network stack sees this identically to "no internet." There is no packet parsing, no forwarding, no real VPN protocol or server: it's a local, in-process dead end.

This differs from a naive single-target implementation in one way: the allow-list is built dynamically from the current selection at service-start time, not hardcoded to one package.

## Module layout (MVVM, manual DI)

```
ui/          Compose screens + ViewModels (AppListScreen, AppListViewModel)
data/        AppRepository (DataStore-backed selection + active-state persistence)
vpn/         AnglerfishVpnService, VpnController (consent + start/stop orchestration)
di/          AppContainer (manual constructor wiring, no Hilt)
```

No dependency injection framework: the app is one screen, one service, one repository. A single `AppContainer` built in `Application.onCreate()` and handed to ViewModels via a factory covers the whole app's wiring without Hilt's codegen/build overhead. Revisit only if scope grows meaningfully.

## Data flow

- **Selection edit** → ViewModel → `AppRepository` write (DataStore) → if blocking is active, ViewModel also triggers a service restart with the new set (see the live-edit decision in [[Product Requirements]]).
- **Activate** → ViewModel → `VpnController` checks `VpnService.prepare()` → one-time Android consent dialog if needed → foreground service starts with the current selected set.
- **Deactivate** → stop-service intent → `onDestroy` closes the tunnel file descriptor → real internet restored immediately for previously-blocked apps.

## Error handling

- `establish()` returns null (another VPN app holds the tunnel, or consent revoked mid-session) → service stops cleanly, user sees a message, state resets to inactive.
- Empty selection at Activate time → blocked at the UI/controller level before any service start is attempted.
- Consent denied → state stays inactive, no crash.
- Process death while active → `START_STICKY` re-reads persisted selection and re-establishes the tunnel on restart, so blocking doesn't silently lapse.

## Testing strategy

- **Unit tests**: app-list filtering, selection logic, `AppRepository` persistence (fake/in-memory DataStore), ViewModel state transitions.
- **Manual/instrumented**: `VpnService` activate/deactivate, consent flow, live-restart-on-change, and process-death recovery — `Builder.establish()` cannot be meaningfully exercised under Robolectric, so these are covered by a documented manual verification checklist instead (see issue [#8](https://github.com/TomasGC/Anglerfish/issues/8)).

## Explicitly independent of Raven

Anglerfish is a brand-new, standalone project. The VPN black-hole mechanic was inspired by a read-only reference in the Raven repo, but no Raven code, module, or dependency is imported or referenced anywhere in this project.
