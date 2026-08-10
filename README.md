# adblock-rs-kt-wrapper

Kotlin/JNI wrapper around [Brave’s adblock-rust](https://github.com/brave/adblock-rust) for Android.

Provides network request checks, redirect/rewrite decisions, cosmetic filtering (hide selectors + scriptlets), filter/resource loading, and engine serialize/deserialize. Built for WebView (and similar) request interception on multiple threads.

Published to Maven Central as `io.github.mlm-games:adblock` (see `gradle.properties` for the current version).

License: MPL-2.0

## Features

- Network blocking via adblock-rust `Engine` (`shouldBlock` / full `BlockDecision`)
- Redirect resources and rewritten URLs (`$redirect`, `$removeparam`, etc.)
- Cosmetic resources: CSS hide selectors and injected scriptlet JS per page URL
- Filter list loading (plain text; multiple lists joined with newlines)
- Scriptlet/redirect resource loading from JSON (Brave-style resources format)
- Engine serialize/deserialize to file (resources must be reloaded after deserialize)
- Thread-safe: Rust side uses a mutex (adblock “single-thread” feature is off)
- Request type helper for WebView Accept headers and Gecko-style types
- Bundled `resources.json` under assets for scriptlets/redirects
- Prebuilt multi-ABI `.so` support, or rebuild with cargo-ndk from Gradle
- ProGuard keep rules for JNI entry points
- minSdk 26, Java/Kotlin 21

## Platform / ABIs

Native library `libadblock_ffi.so` is built for:

- armeabi-v7a
- arm64-v8a
- x86
- x86_64

## Installation

Maven Central (Gradle Kotlin DSL):

```kotlin
dependencies {
    implementation("io.github.mlm-games:adblock:<version>")
}
```

Replace `<version>` with the value of `VERSION_NAME` in this repo’s `gradle.properties` (or the latest release).

## Quick start

```kotlin
import org.mlm.adblock.AdblockEngine
import org.mlm.adblock.RequestTypeMapper
import android.net.Uri

val engine = AdblockEngine.create()

// Load EasyList / uBlock / custom lists (joined with \n if multiple)
engine.loadFilterList(filterListText)

// Load scriptlet/redirect resources (required for +js(...) and $redirect)
// Bundled copy: assets/adblock/resources.json
val resourcesJson = context.assets.open("adblock/resources.json")
    .bufferedReader().use { it.readText() }
engine.loadResources(resourcesJson)

// Network check
val type = RequestTypeMapper.from(Uri.parse(url), acceptHeaderOrGeckoType)
val decision = engine.checkNetworkRequest(url, sourceUrl, type)
if (decision.matched) {
    // block, or serve decision.redirect / decision.rewrittenUrl if present
}

// Cosmetics for a document URL
engine.cosmeticResources(pageUrl)?.let { cos ->
    val css = cos.css()   // selectors { display: none !important; }
    val js = cos.js       // scriptlets to inject at document start
}

// Optional: cache compiled engine
engine.serializeTo(File(cacheDir, "adblock.bin"))
// later:
engine.deserializeFrom(File(cacheDir, "adblock.bin"))
engine.loadResources(resourcesJson) // resources are not in the binary

engine.close()
```

### BlockDecision

| Field | Meaning |
|--------|---------|
| `matched` | Request should be blocked (after exceptions) |
| `important` | Matched an important rule |
| `redirect` | data: URL (or similar) replacement resource |
| `rewrittenUrl` | URL after rewrite rules, if changed |
| `exception` | Exception rule matched (do not block) |

### RequestTypeMapper

Maps:

- Gecko / extension types: `document`, `script`, `image`, `xmlhttprequest`, etc.
- Accept / MIME strings
- Fallback from URL path extension (`.js`, `.css`, images, fonts, media)

Adblock-rust types used: `document`, `subdocument`, `script`, `image`, `stylesheet`, `xmlhttprequest`, `media`, `font`, `websocket`, `other`.

## Building from source

Requirements:

- JDK 21
- Android SDK + NDK
- Rust toolchain
- [cargo-ndk](https://github.com/bbqsrc/cargo-ndk)

```bash
# Optional: force rebuild of native libs
./gradlew :adblock:assembleRelease -PrebuildRust=true
```

If `adblock/src/main/jniLibs` already contains ABIs, Gradle skips the Rust build unless `-PrebuildRust=true` (property name in the build script is `rebuildRust`).

Rust crate: `adblock/src/main/rust` (`adblock` crate 0.13.x, `embedded-domain-resolver`, cdylib `adblock_ffi`).

Publish workflow builds all Android targets and publishes to Maven Central on GitHub Release.

## Layout

```
adblock/
  src/main/
    java/org/mlm/adblock/   # AdblockEngine, RequestTypeMapper
    rust/                  # JNI FFI
    assets/adblock/        # resources.json
    jniLibs/               # prebuilt .so (when present)
```

## Notes

- Resources JSON is not part of serialized engine state; call `loadResources` after `deserializeFrom`.
- Cosmetics and scriptlets depend on both filter lists and loaded resources.
- This library is the engine only; you wire it into WebView `shouldInterceptRequest`, Gecko, or another stack yourself.

## License

MPL-2.0. See [LICENSE](LICENSE).
---

Features are listed once each, without stacking the same capability under multiple headings. Formatting stays plain Markdown (headings, tables, code blocks only). If you want, I can adjust tone (shorter/longer), add install badges, or tailor the adblock README more toward WebView vs Gecko.
