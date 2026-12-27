# Contributing

Kestara WebRTC accepts focused bug reports and pull requests.

## Prepare the repository

Install these tools:

- JDK 25 to match CI. The JVM library targets Java 17.
- rustup to install the compiler and components pinned in [rust-toolchain.toml](rust-toolchain.toml)
- The C toolchain for each Kotlin/Native target that you build

Run `rustup toolchain install --no-self-update` from the repository root before starting Gradle. Add each cross target with `rustup target add <target>` in the same directory. The Gradle wrapper downloads Gradle and the Kotlin/Native compiler.

## Verify a change

Run all checks before you open a pull request:

```bash
./gradlew check
```

This command compiles the shared Kotlin API, the JVM adapter, the host Kotlin/Native target, and Rust. It runs shared integration tests, Rust tests, Rustfmt, Clippy, and ktlint.

For target-specific changes, compile each affected target on its matching host:

```bash
./gradlew compileKotlinLinuxArm64
./gradlew compileKotlinMacosArm64
./gradlew compileKotlinMingwX64
```

The GitHub Actions matrix verifies Linux, macOS, and Windows. It also cross-compiles `linuxArm64`.

## Keep platform boundaries small

Put public behavior and validation in `commonMain`. Use `jvmMain` and `nativeMain` only for platform interop. Do not expose JNI, C pointers, cinterop types, or Rust types in the public API.

Keep the JNI and C ABI functions handle-based. Catch Rust panics before they cross either boundary. Do not invoke application code on Rust protocol threads.

## Commit messages

Use Conventional Commit format:

```text
<type>(<scope>): <description>
```

Use an imperative and concise description. Add a commit body when the reason is not clear from the description.

## Pull requests

Keep each pull request focused on one change. Describe the behavior, the reason for the change, and the verification that you completed.

## Git hooks

Install [Lefthook](https://lefthook.dev/install/) 1.13.6 or newer, then run `lefthook install` once per checkout.
The pre-commit hook checks staged whitespace. Staged Rust changes trigger Rustfmt.
Staged Kotlin or Gradle Kotlin DSL changes trigger `./gradlew spotlessCheck`.
To format Kotlin files, run `./gradlew spotlessApply`.
The commit-message hook checks the first line for Conventional Commits and accepts Git's merge, revert, fixup, squash, and amend subjects.

Before pushing source or build-script changes, the hook runs `./gradlew check`.
Install the [cargo-deny version used in CI](.github/workflows/cargo-deny.yml).
The pre-push hook checks changes to `native/Cargo.toml`, `native/Cargo.lock`, and `deny.toml`.
Run `cargo deny --manifest-path native/Cargo.toml --locked check` from the repository root to check Rust dependencies.
The pre-push hook compares `HEAD` with the branch's upstream. Keep the upstream set to the branch that you push.
