# vivo / OriginOS silently clears an AccessibilityService setting on background

Device: vivo X200 Pro (PD2405), OriginOS 5 / Android 15, build 15.0.26.6.W10.V000L1.

## Symptom

An app's AccessibilityService is enabled and working. When the app leaves the foreground
(HOME, recents, or switching to another app), the system clears
`secure/enabled_accessibility_services` and unbinds the service. Re-enabling it from the
Settings UI bounces back off within ~1 s. The toggle appears broken even though nothing
in the app changed.

## Two layers of clearing

1. **capabilities rule.** A service declared with `canRetrieveWindowContent="false"` is
   unbound and cleared when the app backgrounds. Setting it `true` (even if the service
   never reads window content) makes it survive.

2. **working-set / freeze writer.** After the 15.0.26.6 update, a silent system_server
   writer (WorkingStateManager + QoS DelayGC) clears `enabled_accessibility_services` for
   a11y apps that are not in the DelayGC whitelist / working set, on every background
   transition. Sideloaded (debug) apps are not whitelisted; store-installed apps are.

## Evidence

- Comparison: enable two services (one sideloaded, one store-installed). Two seconds later
  only the store-installed one remains in the setting.
- `dumpsys activity processes`: the sideloaded app is a freeze candidate
  (oom adj 200, `isShouldNotFreeze=false`); the store app survives.
- `dgc_arg: request backgroud gc` logged ~1 s before each unbind.
- DelayGCPolicy whitelist (from the device jar): no seed for the sideloaded app.
- The ECM disable path (`isAccessibilityTargetAllowed` -> "disallowed by device admin
  policy") never logged, so Enhanced Confirmation Mode is not the trigger.

## Timeline

- ~1 month prior: stable (writer dormant / learning scan below threshold).
- 12-11: `com.vivo.aiengine` updated.
- 12-15: system update 15.0.26.6 + `com.vivo.hiboard` updated; writer activates; the
  learning scan adds the app to `accessibility_report_black_names`.
- 12-18: scan crosses the threshold -> the setting is cleared on every background
  transition.

## Workaround

- `canRetrieveWindowContent="true"` (kills layer 1).
- A ContentObserver watchdog in a persistent FGS that re-puts
  `enabled_accessibility_services` when cleared, throttled to 500 ms (kills layer 2's
  bounce-back).

## For those who come after

If your a11y permission "bounces back" on a vivo / OriginOS device after an update, it is
not your code: the smart-background writer clears it. Either get the app whitelisted
(store install) or re-put the setting from a persistent foreground service.
