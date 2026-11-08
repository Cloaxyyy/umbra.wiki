# Building from source

Umbra is a [Tauri 2](https://tauri.app) app. The backend is Rust in `src-tauri/src`. The frontend is Vue 3 and TypeScript in `src/`. It builds on Windows.

## Prerequisites

- [Bun](https://bun.sh)
- Rust stable, installed with [rustup](https://rustup.rs)
- The Microsoft C++ build tools (MSVC), which Rust needs on Windows

The Tauri CLI comes with the project's dev dependencies, so you run it through Bun.

## Get the code

```
git clone https://github.com/Cloaxyyy/umbra.git
cd umbra
bun install
```

## Run in development

```
bun run tauri dev
```

This starts the Vite dev server on `http://localhost:1420` and opens Umbra.

## Build an installer

```
bun run tauri build
```

This runs `bun run build` for the frontend, then builds the Rust app and the NSIS installer. By default the installer lands in:

```
src-tauri\target\release\bundle\nsis\
```

If you set a different Cargo target directory, for example in `src-tauri/.cargo/config.toml`, the output goes under that folder instead.

## Checks and tests

Type check and build the frontend:

```
bun run build
```

This runs `vue-tsc --noEmit` and then `vite build`.

Run the Rust tests:

```
cargo test --manifest-path src-tauri/Cargo.toml
```

These are the same steps the **Check** workflow runs on every push to `main` and every pull request.

A few tests are marked as ignored because they need a real Roblox build, real Roblox logs or network access. For example, this builds a throwaway instance against an installed build (bash syntax):

```
UMBRA_TEST_GUID=version-... cargo test --manifest-path src-tauri/Cargo.toml real_build -- --ignored
```

## Releases

The **Release** workflow runs when a tag starting with `v` is pushed. It installs dependencies, builds, runs the tests, then builds and publishes the installer to GitHub releases. It signs the update files with the `TAURI_SIGNING_PRIVATE_KEY` secret so the [updater](Updates) can verify them.

## Updating the flag allow-list

The allow-list Umbra downloads lives in `flags/allowlist.json`. It is a JSON array of flag names. Umbra keeps up to 1000 names, and each name may only use letters, numbers and underscores. A copy of the list is also built into `src/flags.ts` as the fallback.
