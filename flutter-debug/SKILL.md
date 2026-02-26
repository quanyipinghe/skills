---
name: flutter-debug
description: "Systematic debugging skill for Flutter/Dart mobile development. Use when diagnosing and fixing Flutter app issues including: widget rendering errors (RenderFlex overflow, constraints), state management bugs (Provider, BLoC, Riverpod, setState lifecycle), build/compile failures, dependency conflicts, code generation issues (build_runner, freezed), navigation/routing problems, platform channel errors, network/API failures, performance issues (jank, rebuilds, memory leaks), and platform-specific problems (iOS signing/CocoaPods, Android Gradle/manifest). Covers environment triage, error classification, DevTools usage, and cross-platform verification."
---

# Flutter Debug

> **Iron Law:** Reproduce first, understand second, fix third. Random `setState` hacking and blind `flutter clean` waste more time than any bug.

## Overview

This skill provides a systematic, phase-driven approach to debugging Flutter mobile applications. Every bug follows the same pipeline — no skipping phases, no guessing.

```
Environment Triage → Reproduce & Classify → Isolate & Diagnose → Fix & Verify
```

<HARD-GATE>
You MUST complete each phase before advancing to the next. If you cannot reproduce the bug, you cannot diagnose it. If you cannot diagnose it, you cannot fix it. "It works on my machine" is not a diagnosis.
</HARD-GATE>

---

## Phase 0: Environment Triage

**Before touching any application code**, verify the environment is healthy.

### Checklist

```bash
# 1. Check Flutter SDK and toolchain health
flutter doctor -v

# 2. Verify Dart SDK version matches pubspec.yaml constraints
dart --version

# 3. Check for dependency issues
flutter pub outdated

# 4. Ensure clean dependency state
flutter pub get
```

### Quick-Exit Conditions

If any of these are true, fix the environment first — the bug may not be in your code:

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `flutter doctor` shows red X | Missing platform toolchain | Install Xcode CLI tools / Android SDK |
| SDK version mismatch | Wrong Flutter channel/version | `flutter channel stable && flutter upgrade` |
| `pub get` fails with version solving | Dependency conflict | Check `pubspec.yaml` constraints, run `flutter pub deps` |
| CocoaPods out of date | Stale iOS native deps | `cd ios && pod install --repo-update` |
| Gradle sync failed | Android build tools mismatch | Check `android/build.gradle` `classpath` and `compileSdkVersion` |

**Only proceed to Phase 1 when `flutter doctor` is fully green** (or remaining issues are unrelated to the bug).

---

## Phase 1: Reproduce & Classify

### 1.1 Reproduce the Bug

- Find the **minimal, reliable reproduction steps**
- Note: hot reload vs hot restart vs cold start — some bugs only appear on cold start
- Test on both physical device and emulator/simulator if possible
- Record the **exact error message**, stack trace, or visual symptom

### 1.2 Classify the Error

Read the error output and classify into exactly one category:

| Category | Key Signals |
|----------|-------------|
| **Build/Compile** | `Error: ...` at compile time, `dart analyze` failures, `build_runner` errors |
| **Widget/Rendering** | `RenderFlex overflowed`, `No Material widget found`, `Incorrect use of ParentDataWidget`, red/yellow error screen |
| **State Management** | `setState() called after dispose()`, `ProviderNotFoundException`, stale UI, state not updating |
| **Navigation/Routing** | `Could not find a generator for route`, `Navigator operation requested with a context that does not include a Navigator` |
| **Platform Channel** | `MissingPluginException`, `PlatformException`, native crash logs |
| **Network/API** | `SocketException`, `HandshakeException`, JSON decode errors, HTTP status codes |
| **Performance** | Jank in profile mode, high rebuild counts, growing memory in DevTools |
| **iOS-Specific** | Signing errors, `pod install` failures, `Info.plist` issues, App Transport Security |
| **Android-Specific** | Gradle errors, `minSdkVersion` conflicts, ProGuard/R8 issues, manifest merge failures |

---

## Phase 2: Isolate & Diagnose

Use the category-specific diagnostic path below. **Do not skip to a fix.**

### Build/Compile Errors

```bash
# Run static analysis
flutter analyze

# For code generation issues
dart run build_runner build --delete-conflicting-outputs

# For dependency conflicts — inspect the dependency tree
flutter pub deps
flutter pub outdated

# Nuclear option (ONLY after understanding the error)
flutter clean && flutter pub get
```

**Decision tree:**
1. Is it a Dart analysis error? → Read the error, fix the Dart code
2. Is it a dependency version conflict? → Check `pubspec.yaml` version constraints, use `dependency_overrides` as last resort
3. Is it a code generation error? → Ensure `build_runner` and generators (`freezed`, `json_serializable`, etc.) are version-compatible, then re-run generation
4. Is it a platform compile error? → Move to iOS-Specific or Android-Specific section

### Widget/Rendering Errors

**Key principle:** Flutter layout errors are almost always about **constraints**. The parent tells the child its constraints, the child picks a size within those constraints.

**Diagnostic steps:**
1. Read the error message carefully — Flutter rendering errors are exceptionally descriptive
2. Identify the offending widget in the stack trace
3. Use **Widget Inspector** in DevTools to visualize the widget tree and constraints
4. Trace the constraint chain from the root to the failing widget

**Common constraint flow issues:**
- `Column`/`Row` children using `Expanded` inside `ScrollView` → Remove `Expanded` or wrap `Column` in a constrained parent
- Unbounded height/width → Ensure the parent provides finite constraints
- `IntrinsicHeight`/`IntrinsicWidth` performance traps → Prefer `ConstrainedBox` or explicit sizes

### State Management Errors

**Diagnostic steps:**
1. **Identify the state management approach** (setState, Provider, Riverpod, BLoC, GetX, MobX)
2. **Trace the state flow:**
   - Where is state created?
   - Where is state mutated?
   - Where is state consumed?
   - Is the provider/bloc scoped correctly in the widget tree?
3. **Check lifecycle issues:**
   - `setState` called after `dispose()`? → Guard with `if (mounted)` check
   - Listener not cancelled in `dispose()`? → Cancel all subscriptions
   - `BuildContext` used after widget is unmounted? → Store reference is stale

**Provider-specific:**
```dart
// Debug: Print the provider tree
// Use ProviderScope.overrides for testing
// Check that ProviderScope wraps the consuming widget
```

**BLoC-specific:**
- Verify event → state mapping in the bloc
- Check that `BlocProvider` is above the consuming `BlocBuilder`/`BlocListener`
- Use `bloc_concurrency` to understand event processing order

### Navigation/Routing Errors

1. Check route registration — is the route defined in `MaterialApp.routes`, `onGenerateRoute`, or the router config?
2. Check `BuildContext` — the context must be **below** `Navigator` in the widget tree
3. For GoRouter/auto_route: verify route paths, parameter types, and guard logic
4. For deep links: test with `flutter run` + `adb shell am start` / `xcrun simctl openurl`

### Platform Channel Errors

1. Check that the plugin is properly registered:
   - iOS: `ios/Podfile` includes the plugin, `pod install` ran successfully
   - Android: plugin appears in `.flutter-plugins`
2. Check platform-specific implementation exists for the method being called
3. Read native logs:
   ```bash
   # Android
   adb logcat -s flutter

   # iOS (simulator)
   xcrun simctl spawn booted log stream --predicate 'subsystem == "io.flutter"'
   ```
4. Verify permissions in native config files (`Info.plist`, `AndroidManifest.xml`)

### Network/API Errors

1. **Check connectivity first** — is the device/emulator online?
2. **Inspect the actual request/response** using DevTools Network tab or a proxy (Charles/Proxyman)
3. **Common traps:**
   - Android emulator uses `10.0.2.2` for host machine localhost, not `localhost`
   - iOS App Transport Security blocks non-HTTPS by default
   - Certificate pinning failures need explicit bypass in debug
4. **Serialization errors** → Compare the actual JSON response with your model class, check `fromJson`/`toJson`

### Performance Issues

```bash
# Run in profile mode (NOT debug — debug mode has different performance characteristics)
flutter run --profile
```

**In DevTools:**
1. **Performance tab** → Look for long frame build/render times
2. **Widget rebuild tracker** → Identify widgets rebuilding too often
3. **Memory tab** → Check for growing allocations (memory leak indicators)
4. **CPU Profiler** → Identify expensive function calls

**Common performance killers:**
- `setState` at a high-level widget causing entire subtree rebuilds → Push state down, use `const` constructors
- Building expensive widgets inside `ListView.builder` without caching → Use `AutomaticKeepAliveClientMixin` or extract constants
- Large images without caching → Use `cached_network_image`, resize images server-side
- Synchronous work on main isolate → Move to `compute()` or `Isolate.run()`

### iOS-Specific

```bash
# Clean and reinstall pods
cd ios && rm -rf Pods Podfile.lock && pod install --repo-update && cd ..

# Check signing
open ios/Runner.xcworkspace  # Verify team & bundle ID in Xcode
```

| Issue | Diagnostic |
|-------|-----------|
| Signing error | Check Team ID in Xcode → Signing & Capabilities |
| `pod install` version conflict | Check `Podfile` platform version, run `pod repo update` |
| Archive/release crash | Check for `#if DEBUG` guarded code, missing release configs |
| Permission not working | Verify `Info.plist` has the usage description key |
| App Transport Security | Add exception domain in `Info.plist` or use HTTPS |

### Android-Specific

```bash
# Clean Gradle cache
cd android && ./gradlew clean && cd ..

# Check for manifest merge issues
cd android && ./gradlew :app:processDebugManifest && cd ..
```

| Issue | Diagnostic |
|-------|-----------|
| `minSdkVersion` conflict | Set `android.defaultConfig.minSdkVersion` to the higher value required by plugins |
| Multidex error | Enable multidex in `android/app/build.gradle` |
| ProGuard/R8 stripping | Add keep rules in `proguard-rules.pro` |
| Gradle version mismatch | Update `distributionUrl` in `gradle-wrapper.properties` |
| Namespace missing (AGP 8+) | Add `namespace` to `android/app/build.gradle` |
| `JAVA_HOME` mismatch | Set JAVA_HOME to the JDK version Gradle expects |

---

## Phase 3: Fix & Verify

### Fix Principles

1. **Minimal fix** — Change the least amount of code that resolves the root cause
2. **Fix the cause, not the symptom** — Wrapping in `try-catch` is not a fix
3. **One fix at a time** — Don't bundle unrelated changes
4. **Understand WHY it works** — If you can't explain the fix, you haven't found the root cause

### Verification Checklist

After applying the fix, verify ALL of the following:

- [ ] `flutter analyze` passes with no new warnings or errors
- [ ] Existing tests pass: `flutter test`
- [ ] The original reproduction steps no longer trigger the bug
- [ ] Hot reload still works correctly (no stale state)
- [ ] Test on **both platforms** (iOS and Android) if applicable
- [ ] No visual regression in the affected screens
- [ ] No performance regression (check in profile mode if relevant)
- [ ] Edge cases tested (empty state, error state, loading state)

---

## Common Error Patterns — Quick Reference

| Error | Root Cause | Fix |
|-------|-----------|-----|
| `A RenderFlex overflowed by N pixels` | Child content exceeds parent constraints | Wrap in `Expanded`, `Flexible`, or `SingleChildScrollView` |
| `setState() called after dispose()` | Async callback fires after widget unmount | Guard with `if (mounted)` or cancel the async operation |
| `No Material widget found` | Widget requires `Material` ancestor | Wrap in `Scaffold` or `Material` |
| `Looking up a deactivated widget's ancestor` | Using stale `BuildContext` | Don't store context, don't use context after `await` without mounted check |
| `Vertical viewport was given unbounded height` | `ListView` inside `Column` without constraints | Wrap `ListView` in `Expanded` or set `shrinkWrap: true` (with caution) |
| `type 'Null' is not a subtype of type 'String'` | Null safety violation, JSON field missing | Check API response, use nullable types, add null checks in `fromJson` |
| `MissingPluginException` | Plugin not registered on platform | Run `flutter clean && flutter pub get`, rebuild |
| `Scaffold.of() called with a context that does not contain a Scaffold` | Wrong context used | Use `Builder` widget or `ScaffoldMessenger.of(context)` |
| `RangeError (index): Invalid value` | List accessed out of bounds | Check list length before accessing, verify data source |
| `Bad state: Stream has already been listened to` | Broadcast stream reuse | Use `.asBroadcastStream()` or create new stream |
| `Unhandled Exception: Connection refused` | Backend not running or wrong host | Check URL, use `10.0.2.2` on Android emulator |
| `Could not find the correct Provider` | Provider not above consumer in tree | Move `ProviderScope`/`MultiProvider` higher in tree |
| `The method 'build' was called on null` | Controller/state accessed before init | Initialize in `initState`, check for null |
| `Incorrect use of ParentDataWidget` | Widget expects specific parent (e.g., `Expanded` outside `Flex`) | Move widget under correct parent (`Row`, `Column`, `Flex`) |
| `Build failed: Dart compilation error` | Syntax or type error in Dart code | Read the error line, run `dart analyze` |
| `Cocoapods could not find compatible versions` | iOS dependency version conflict | `pod repo update`, check `Podfile` platform version |
| `Execution failed for task ':app:mergeDebugResources'` | Android resource conflict | Check duplicate resources, clean Gradle cache |
| `The getter 'length' was called on null` | Null list/string access | Use `?.length` or ensure non-null initialization |
| `DioException / http.ClientException` | Network request failure | Check connectivity, URL, headers, timeout settings |

---

## Red Flags & Anti-Patterns

### Thoughts That Should Trigger a Pause

| You're thinking... | What you should do instead |
|-------|-----------|
| "Let me just `flutter clean` and try again" | Read the actual error message first |
| "I'll wrap this in a `try-catch`" | Find and fix the root cause |
| "Let me add `setState` here to force a rebuild" | Understand why the widget isn't rebuilding |
| "I'll just use `!` to force-unwrap this nullable" | Handle the null case properly |
| "Let me downgrade this package" | Understand the version conflict first |
| "Works on iOS, skip Android testing" | Test both platforms, always |
| "The error is in the framework/plugin, not my code" | 99% of the time, it's your code |
| "Let me restart the IDE / emulator" | That masks the problem, doesn't fix it |

### Anti-Patterns

- **Shotgun debugging** — Making multiple changes at once and hoping one works
- **Cargo-cult `flutter clean`** — Running clean/rebuild as a ritual instead of understanding the error
- **Silent error swallowing** — `catch (e) {}` with empty body
- **Override-driven development** — Using `dependency_overrides` without understanding why versions conflict
- **Debug-only code in production** — Leaving `print()` statements, debug banners, test endpoints

---

## Debugging Tools Reference

| Tool | When to Use | Command / Access |
|------|------------|-----------------|
| `flutter analyze` | Static analysis, type errors, lint | `flutter analyze` |
| `flutter test` | Run unit/widget/integration tests | `flutter test [path]` |
| `dart fix` | Auto-fix common Dart issues | `dart fix --apply` |
| **DevTools** (Widget Inspector) | Inspect widget tree, constraints, properties | `flutter run` → press `D` or open DevTools URL |
| **DevTools** (Performance) | Frame rendering times, jank detection | Use in **profile** mode only |
| **DevTools** (Memory) | Memory leaks, allocation tracking | DevTools → Memory tab |
| **DevTools** (Network) | HTTP request/response inspection | DevTools → Network tab |
| **DevTools** (CPU Profiler) | Function-level performance analysis | DevTools → CPU Profiler tab |
| `flutter run --verbose` | Detailed build/run output | For build/startup issues |
| `flutter logs` | Real-time device logs | `flutter logs` |
| `adb logcat` | Android native + Flutter logs | `adb logcat -s flutter` |
| Xcode Console | iOS native + Flutter logs | Run from Xcode, check console |
| `flutter drive` | Integration test execution | `flutter drive --target=test_driver/app.dart` |
| `flutter pub deps` | Dependency tree visualization | Resolve version conflicts |

---

## Escalation Path

If you've completed all phases and the bug persists, or if the same category of bugs keeps recurring:

1. **3+ failed fix attempts** → Stop. Re-read the original error from scratch. Your mental model of the bug is likely wrong.
2. **Recurring state management bugs** → The state architecture may be wrong. Consider whether the current approach (setState/Provider/BLoC/Riverpod) is appropriate for the app's complexity.
3. **Recurring platform channel issues** → Check if a maintained plugin already solves the problem. Don't maintain custom platform channels when a community solution exists.
4. **Performance issues won't resolve** → Profile in release mode. Debug/profile mode performance doesn't reflect production. Consider architecture changes (lazy loading, pagination, isolate-based computation).
5. **Build system chaos** → Lock dependency versions in `pubspec.lock`, pin Flutter SDK version with `fvm` (Flutter Version Management).
