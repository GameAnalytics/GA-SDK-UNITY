# Contributing

This repository is the GameAnalytics Unity SDK, a Unity Package Manager package (`com.gameanalytics.sdk`). What ships is the whole repository as a package: C# scripts, editor tools and prebuilt native SDK binaries. Game developers install it from this repository, OpenUPM or a `.unitypackage`.

## Where development happens

The SDK is developed in a private repository. Every release is published into this repository by a script, which replaces the package files, the version and `CHANGELOG.md`, so a code change merged here directly is overwritten at the next release. Only `README.md`, `LICENSE.md`, `Documentation~/` and `.github/` are maintained in this repository itself.

A pull request here is still the way to propose a change. The SDK team reviews it, carries an accepted change into the development repository, and it ships in the next release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the SDK version
- the platforms and OS versions
- the Unity version
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

### The files

| What | Where |
| --- | --- |
| Public API | `Runtime/Scripts/GameAnalytics.cs`, namespace `GameAnalyticsSDK`, static PascalCase methods, overloads instead of options objects |
| Dispatcher and Editor stub | `Runtime/Scripts/Wrapper/GA_Wrapper.cs` |
| Platform backends | `Runtime/Scripts/Wrapper/`: `GA_AndroidWrapper.cs`, `GA_AppleWrapper.cs` (iOS, tvOS), `GA_CppWrapper.cs` (Windows, macOS, Linux), `GA_WebGLWrapper.cs` |
| Native glue | `Runtime/Apple/GameAnalyticsUnity.m`, `Runtime/WebGL/GameAnalyticsUnity.jslib`. The Android bridge `Runtime/Android/unity_gameanalytics.jar` has no source here |
| Enums | `Runtime/Scripts/Enums.cs` |
| PlayMaker actions | `Runtime/Playmaker/` |
| Version | `package.json` (`version`) and `Runtime/Scripts/Setup/Settings.cs` (`VERSION`), plus the top entry of `CHANGELOG.md` |
| Core SDK binaries | `Runtime/Android/gameanalytics.aar`, `Runtime/Apple/GameAnalytics.xcframework`, `Runtime/Windows/`, `Runtime/MacOS/`, `Runtime/Linux/`, `Runtime/WebGL/GameAnalytics.jspre`. Their versions are listed in `Editor/GA_NativeSdkVersions.cs` |
| Docs | `README.md`, `Documentation~/index.md`, `CHANGELOG.md`, and the [Unity SDK page](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/game-engine-sdks/unity) |

A public function exists in `GameAnalytics.cs`, in `GA_Wrapper.cs` and in every backend file, and the Apple and WebGL glue where it reaches native code. Each backend compiles only for its own platform behind `#if` guards, so a function missing from one backend only fails on that platform.

### Checking a change

There is no build script, test project or CI in this repository, since compiling needs the Unity Editor. Open the package in a Unity project and build for each platform your change touches. Do not bump the version or edit `CHANGELOG.md` in a pull request here: both are written when the release is published, and the changelog entry is added then.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in the core SDK of every platform you wire them to. Keep the arguments' meaning and order.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platforms for a newer release too. Look releases up, never work from memory.
- The version is one string in every location listed above. It is bumped at publish, never in a pull request here.
- Configuration functions take effect when called before initialize.
- Callbacks complete exactly once. Bad input never crashes the game: missing or wrong-typed arguments fall back to the same defaults on every platform.
- Tests come from the GameAnalytics API, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: no tests, fixtures or demo in the package, and no new runtime dependency.
- No secrets. Never commit game keys, secret keys or signing material.
- Docs, sample and tests change in the same pull request as the API.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- Every file and folder has a committed `.meta` file. Add one with each new file, and never delete or regenerate one: Unity references assets by the GUID inside.
- The core SDK binaries listed above are never edited or replaced by hand.
- `Editor/GA_NativeSdkVersions.cs` is generated. Do not edit it.
- Keep the `#if` platform guards in each wrapper file intact.
- `GA_MonoWrapper.cs` is a legacy desktop path behind `GA_USE_MONO_WRAPPER`. Do not extend it.
- Do not change the path built in `configureLegacyWritablePath()` in `GA_CppWrapper.cs`. It keeps existing desktop players on their stored data.
- `package.json` sets the minimum Unity version. Raise it only for a reason, and say so in the pull request.
- The vendored desktop binaries are x86-64 for Windows and Linux and arm64 only for macOS. That is deliberate.

### The pull request

One change per pull request, with the code and docs on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the commands you ran, or the Unity builds you made, and their results
- anything you could not verify, and why

## The core SDKs are off limits

This SDK is built on four core SDKs: the [C++ SDK](https://github.com/GameAnalytics/gameanalytics-sdk-cpp) on desktop, the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID), the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS) and the [JavaScript SDK](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT) on WebGL. Their binaries and source copies in this repository are never edited, and nothing here uses a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.
