# ROS-Injector

Rust manual-map DLL injector. Polls for a target process, resolves a payload
from a local path or a GitHub release, maps it with a hand-written
position-independent mapper, and ships inside an encrypted two-stage stub.

Rebuilt from the C++ `zyxnlcs` loader with the same flow and the same console
output. The mapper stage is dependency-free, so the inner loader builds offline.

```
zynxlc.exe
  ├─ source local  → D:\ROS\RosInternalDP\build\Release\RoslegInternal.dll
  └─ source github → https://github.com/Kyouzo/RosInternalDP/releases/latest/download/RoslegInternal.dll
        │
        ├─ poll for ros64.exe
        └─ manual map (or slimegetem driver with TRY_KERNEL_DRIVER)
```

## Requirements

- Windows x64, MSVC toolchain (`x86_64-pc-windows-msvc`), Rust 1.85+.
- Administrator: the target is opened with full VM rights and both manifests
  request elevation.
- Network access for `SOURCE = Source::Github`.

## Build

```powershell
.\build.ps1                 # loader: cargo build --release, pin .text, verify
.\build.ps1 -Check          # verify the existing pin, write nothing
.\crypter-build.ps1         # encrypted stub (default ship artifact)
.\crypter-build.ps1 -Plain  # pinned loader only, for debugging
```

The default build is a two-stage pipeline:

1. `cargo build --release --no-default-features` produces the plain loader.
2. `crypter\crypt` encrypts it into `crypter\stub\encrypted_Input.bin` with a
   random 32-byte key (`crypter\stub\key.txt`).
3. The key is copied to `crypter\stub\src\key.txt` and the stub is built; its
   resource carries the ciphertext.
4. `crypter\stub\target\release\stub.exe` is copied over `zynxlc.exe`.

The shipped binary is the stub. It decrypts its own resource in memory, drops
the loader in a random `%TEMP%` file, starts it, waits, and deletes the file.
Strings, repository URL and the local DLL path never appear in the outer
executable, and the plain loader never sits on disk at rest.

`-Plain` skips the crypter and copies the raw loader — the build you want when
debugging with a console and a breakpoint.

The outer stub embeds `crypter\stub\app.manifest` (`requireAdministrator`); the
inner loader is built with `--no-default-features` so it carries no manifest of
its own and inherits the stub's elevated token.

Plain cargo still builds the raw loader:

```powershell
cargo build --release
```

## Usage

```
zynxlc
```

No arguments, no flags, no configuration file. Run it and it asks for the
licence key; set `KEYAUTH_KEY` to skip the prompt when the loader is started by
a launcher or a test script.

The three compile-time switches live at the top of `src/main.rs`:

```rust
const SOURCE: Source = Source::Github;   // or Source::Local
const CHECK_ONLY: bool = false;          // resolve/verify the payload, then exit
const TRY_KERNEL_DRIVER: bool = false;   // slimegetem first, manual map after
```

Change one and rebuild. Nothing on the command line can override them, so a
patched copy cannot be talked into a different DLL by whoever runs it.

`Source::Local` mirrors the shipped C++ debug build: the DLL comes from the
configured local path, `ros64.exe` is polled once a second, then the image is
manual-mapped.

`Source::Github` deletes the old file, downloads the release asset into the
configured DLL path, verifies the PE header, then maps it.

Every payload — local or downloaded — must start with `MZ`, and a failed or
empty transfer removes the file, so an HTML error page can never reach the
mapper.

## GitHub release resolution

```
https://github.com/Kyouzo/RosInternalDP/releases/latest/download/RoslegInternal.dll
```

`latest` is resolved by the loader, not by GitHub's redirect: tag, release id,
asset id and size are read through the API on every run, so publishing a new
release needs no edit, rebuild or constant update. A pinned tag still works —
`.../releases/download/<tag>/RoslegInternal.dll` requests that exact release.

The browser-style release URL is never fetched directly:

1. `GET /repos/{owner}/{repo}/releases/latest` (or `/releases/tags/{tag}` when
   the URL carries a tag) finds the asset and its `/releases/assets/{id}` URL.
2. `GET /releases/assets/{id}` with `Accept: application/octet-stream` answers
   302 to a pre-signed CDN URL; WinHTTP follows it.

`/releases/latest` returns the newest published, non-draft, non-prerelease
release. Marking a release as a prerelease takes it out of the `latest` slot.

Both hops are anonymous. The release asset must be public; the loader sends no
`Authorization` header and carries no GitHub credential, so there is nothing in
the binary to recover and nothing that expires. A private repo answers 404 on
the metadata call and `AccessDenied` is reported as "the release asset is not
public".

## Project layout

| File | Role |
| --- | --- |
| `src/main.rs` | licence prompt, source toggle, pid poll, injection dispatch |
| `src/console.rs` | spinner and status output |
| `src/net.rs` | WinHTTP + GitHub release resolution |
| `src/process.rs` | Toolhelp process discovery |
| `src/pe.rs` | PE header reader used by the mapper |
| `src/sys.rs` | raw Win32 declarations, `OwnedHandle`, wide-string helpers |
| `src/inject/nt.rs` | dynamic `ntdll` export resolution |
| `src/inject/manual_map.rs` | allocate, write, relocate, thread, verify |
| `src/inject/shellcode.rs` | position-independent mapper stub (`global_asm!`) |
| `src/inject/kernel.rs` | `slimegetem` IOCTL path |
| `crypter/crypt` | encrypter CLI: pad, permute, Feistel, ChaCha20, HMAC, Base85 |
| `crypter/stub` | outer loader: anti-VM checks, resource decryption, temp drop |

## Mapper stub

The C++ stub was a `#pragma optimize("", off)` function measured between two
labels. Rust cannot produce a stable blob from a normal function, so the stub is
hand-written x64 assembly between `mm_shellcode` and `mm_shellcode_end`. It is
fully position independent: `rcx` holds the `MmData` pointer, every address is
register-relative, and the 40-byte `MmData` layout is pinned with `offset_of!`
const assertions. It applies base relocations, resolves imports, runs TLS
callbacks, then `DllMain`, in the same order as the original `mm.h`.

`InjectDLLViaNTAPI` — the `LoadLibraryW` remote-thread path — was dead code in
the C++ original and is intentionally not ported.

## Stub internals

- Resource decryption: Base85 → ChaCha20 → HMAC check → Feistel → unpad.
- API resolution by Jenkins one-at-a-time hash over PEB module lists, no
  `GetProcAddress` strings in the outer binary.
- Anti-VM checks for hypervisor artefacts and known virtual hardware.
- Obfuscated sleeps (timer-queue, VEH-assisted and thread variants) with a
  RDTSC-based timing guard.
- Payload written to `%TEMP%` with `FILE_ATTRIBUTE_TEMPORARY`, launched with
  `CreateProcessW`, deleted after the child exits.

## Tests and checks

```powershell
cargo test --release --no-default-features
cargo clippy --all-targets
cargo fmt --check
```

The default `embed-manifest` feature embeds `app.manifest` (UAC
`requireAdministrator`). The resulting executable cannot be started by the test
harness (Windows error 740), so tests disable default features; the manifest is
only a link step, nothing in the code depends on it.

## Changing target and repository

Everything that names the target lives in two blocks:

| Where | What |
| --- | --- |
| `src/main.rs` - top of file | `TARGET_PROCESS`, `DLL_PATH`, `GITHUB_RELEASE_URL`, `SOURCE`, `CHECK_ONLY`, `TRY_KERNEL_DRIVER` |
| `src/net.rs` — `mod tests` — top | `OWNER`, `REPO`, `ASSET` (plus fixture-only numbers) |

The asset name is the only part of a release that must stay stable. `latest`
handles the rest at runtime; the fixture numbers in `net.rs` only shape the test
JSON and never reach the network.

The source toggle is a two-variant enum in `src/main.rs`:

```rust
enum Source { Local, Github }
```

`SOURCE` names the variant `main` dispatches on. Flip that one constant to move
between a local file and the release download; both paths stay compiled, so a
flip cannot rot.

## Generated files

| Path | Written by | Tracked |
| --- | --- | --- |
| `target/`, `crypter/*/target/` | cargo | no |
| `zynxlc.exe` | `crypter-build.ps1` | no |
| `crypter/stub/encrypted_Input.bin` | `crypter/crypt` | no |
| `crypter/stub/key.txt`, `crypter/stub/src/key.txt` | `crypter/crypt` / `crypter-build.ps1` | no |
