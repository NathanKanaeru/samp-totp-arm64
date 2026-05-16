# TOTP API for SA-MP — ARM64 build #

Linux ARM64 (aarch64) cross-compile of [philip1337/samp-plugin-totp](https://github.com/philip1337/samp-plugin-totp) — Google Authenticator / TOTP plugin for SA-MP servers, based on the [CppTotp library](https://github.com/Sphinxila/cpptotp).

## Natives

| Native  | Params                              | Return            |
|---------|-------------------------------------|-------------------|
| `Totp`   | `const secret[], step`              | `int` (totp code) |
| `TotpEx` | `const secret[], time, step`        | `int` (totp code) |

## Quick build (Linux ARM64)

Dependencies are vendored under `external/` (the original Zeex repositories were deleted; commits `ed087cc` and `15ffdfc` were re-fetched from `AmyrAhmady/samp-cmake-modules` and `AmyrAhmady/samp-plugin-sdk` respectively).

```sh
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu cmake

mkdir -p build/aarch64 && cd build/aarch64
cmake -DCMAKE_TOOLCHAIN_FILE=../cmake/aarch64-linux-gnu.cmake \
      -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ../..
make -j$(nproc)
```

Output:
- `build/aarch64/build/totp.so`   — ELF 64-bit AArch64 shared object
- `build/aarch64/build/include/a_totp.inc` — Pawn include header

## Native build

To build for the host architecture instead, omit the toolchain file:

```sh
mkdir -p build/host && cd build/host
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ../..
make -j$(nproc)
```

## Patches vs upstream

- Removed all `-m32` flags (`build/cmake/TotpExternal.cmake`, `external/sampcmake/AddSAMPPlugin.cmake`).
- Added `build/cmake/aarch64-linux-gnu.cmake` — CMake toolchain file for `aarch64-linux-gnu-{gcc,g++,ar,ranlib,strip}`.
- Vendored `external/totp`, `external/sampcmake`, `external/sampsdk` directly into the tree (the upstream Zeex repos no longer exist).

## Caveats

The official `samp03svr` is published only as Linux x86 32-bit. An aarch64 `.so` cannot be `dlopen`-ed into the upstream `samp03svr` binary directly — it is intended for SAMP-compatible servers running natively on AArch64.

## License

[MIT](LICENSE) — same as upstream.
