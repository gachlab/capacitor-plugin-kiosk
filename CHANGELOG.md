# Changelog

## Unreleased

## 3.0.0 (2026-12-13)

### ⚠ Breaking changes

Capacitor 9 release. Apps must be on Capacitor 9 to upgrade.

- **Capacitor 9 required:** peer dependency `@capacitor/core >=9.0.0`.
- **Android:** `minSdk` 26 (was 24) and `compileSdk` 37 (was 36), built with AGP 9.4.1 and Gradle 9.8.2. The default values now read `rootProject.hasProperty`, as the Capacitor 9 template does.

### Build

- The Android library now ships `proguard-rules.pro` as consumer rules, so it is ready for the R8 release builds of the Capacitor 9 template.
- The example app (the CI E2E host) uses the Capacitor 9 template: Android edge-to-edge with R8 in release.
- CI runs on Node 24, and the Android E2E no longer saves the shared emulator snapshot (`-no-snapshot-save`), so one job's app state can't leak into the next.

## 2.0.1 (2026-05-21)

### Bug Fixes

- **Build:** Fixed empty `dist/esm/index.d.ts` — `vite-plugin-dts` with `rollupTypes: true` produced an empty types bundle under TypeScript 6 (its internal API Extractor uses TS 5.x and silently dropped all declarations). Removed `rollupTypes` and set `tsconfig.json` `rootDir: "src"` so per-file `.d.ts` files land flat at `dist/esm/` and consumers actually get types instead of `any`.

### Improvements

- Added `publishConfig.access: public` to `package.json` so `npm publish` always treats this scoped package as public without relying on a CLI flag.

## 2.0.0

### Breaking Changes

- **Migrated from Capacitor 5 to Capacitor 8**
- **Package moved** from `cc.elysium.capacitor.plugin.kiosk` to `com.gachlab.capacitor.kiosk`
- **Web stub** now returns `{ value: false }` (was `true`) and throws on enter/exit/toggle
- Requires Android SDK 36, minSdk 24, Java 21

### Bug Fixes

- **Removed `@PluginMethod` from private `isInKioskMode()` helper** — was causing reflection issues
- **Fixed double `call.resolve()` in `toggleKioskMode()`** — enter/exit already resolve, removed duplicate
- **Added try-catch for `SecurityException`** on `startLockTask()`/`stopLockTask()` — now rejects with error message instead of crashing
- **Made `TAG` static final** (was instance field)
- **Removed SDK version check** for `isInLockTaskMode()` — minSdk is now 24, `getLockTaskModeState()` is always available

### Improvements

- Migrated build from Rollup to Vite + vite-plugin-dts
- Upgraded to TypeScript 6, AGP 8.13.0, Gradle 8.14.3
- Removed `jcenter()` repository (deprecated)
- Removed iOS podspec (Android-only plugin)
- Added JSDoc comments to TypeScript interface
- Added tests: 4 web (Vitest), 1 Android (JUnit)
- Added GitHub Actions CI and publish workflow
