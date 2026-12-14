# Android privacy settings — implementation contract

Status: integration specification; the native Android preference screen and JNI wiring are not yet implemented.

## Product defaults

The first-run default is **Maximum protection**. The master Helium Noise preference must be enabled by default. The existing Chromium/Helium feature defaults for Canvas, Audio, and CPU-core noise are enabled by default in the patch series. Do not describe a protection as active unless its corresponding Blink feature and runtime token path are compiled and enabled.

## Settings model

The Android settings page should be added to Chromium's native Android Settings flow using the AndroidX preference infrastructure in `components/browser_ui/settings/android/`.

The page should expose:

- Protection level: Maximum (default), Balanced, Custom.
- Master fingerprint protection switch.
- Canvas readback protection.
- AudioContext / AudioBuffer protection.
- Hardware concurrency reduction.
- Geometry and text-measurement protection (the existing Bromite ClientRects/measureText flags).
- A site exception entry point, backed by the existing `ContentSettingsType::HELIUM_NOISE` setting.

The page must show a clear explanation that browser fingerprinting cannot be eliminated completely and that some sites may have compatibility issues at the strictest level.

## Existing implementation to reuse

This repository already carries the Helium Noise implementation and its settings infrastructure:

- `patches/helium/core/noise/core.patch`
- `patches/helium/core/noise/canvas.patch`
- `patches/helium/core/noise/audio.patch`
- `patches/helium/core/noise/hardware-concurrency.patch`
- `patches/bromite/fingerprinting-flags-client-rects-and-measuretext.patch`
- `patches/helium/settings/helium-noise-settings.patch`

The desktop WebUI settings page uses the profile preference `helium.noise.enabled` and the `helium-noise` content-setting category. The browser-side API in `chrome/browser/helium_noise/helium_noise_settings.h` exposes per-origin state and mutation helpers.

## Required Android integration

1. Add a native Android settings fragment and preference XML, linked from the existing Privacy section.
2. Bind the master switch to the profile-scoped `prefs::kHeliumNoiseEnabled` preference. Do not create an unrelated Java-only SharedPreferences setting.
3. Add a narrow JNI bridge only if the existing Chromium preference bridge cannot expose the registered profile preference safely.
4. Implement level presets as explicit mappings to the supported feature switches. Maximum enables every supported protection; Balanced disables only protections demonstrated to cause compatibility issues; Custom preserves individual selections.
5. Ensure the master switch is a prerequisite for all sub-features. Turning it off must not silently leave a sub-feature active.
6. Keep site exceptions in Chromium's content-settings store, not in a second local database.
7. Persist settings per browser profile and ensure incognito behavior follows Chromium's profile inheritance rules.

## Acceptance tests

- Fresh profile reports Maximum and master protection enabled.
- Settings survive browser process restart.
- Each switch changes the corresponding runtime behavior, not just its displayed state.
- Site exception affects only the selected HTTP(S) origin and is visible after reopening settings.
- A site exception cannot disable protection for unrelated origins.
- Canvas tests compare repeated readbacks in one site context and compare two unrelated sites; verify expected consistency/randomization semantics.
- Audio, hardwareConcurrency, ClientRects, and measureText tests verify their respective feature gates.
- Test common sites for rendering, media playback, login, payments, and WebRTC compatibility.
- Android Settings Search can find the new page.
- Dark mode, large font scale, TalkBack, and screen rotation are tested.

## Build and release gate

The current `android/build.sh` requires a 64-bit x86_64 Linux build host. A phone-only Termux device is not a supported Chromium compilation host. Do not mark this feature complete or publish an APK until the native Android UI, profile preference binding, Chromium build, and device tests all pass.
