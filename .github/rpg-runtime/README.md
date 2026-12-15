# DeSmuME Web Core Build for Retrom

This directory builds the single-threaded EmulatorJS WebAssembly bundle (`desmume-wasm.data`) for `retrom-runtime` with on-demand HTTP Range Content I/O support.

## What this fork changes

- `desmume/src/NDSSystem.cpp`: Guards the full-ROM boot CRC32 scan behind `if (CommonSettings.loadToMemory)` (matching `desmume2015`) so retail `.nds` cartridges stream lazily through `STDFileROMReader` instead of reading 100% of the ROM at startup.
- Enables `-s ASYNCIFY_STACK_SIZE=65536 -s ASYNCIFY_IMPORTS=wasi_snapshot_preview1.fd_read` when linking with pinned `EmulatorJS/RetroArch` (`6dd4353937ef48b6ec0bfbdbb15d1c5992d86927`), single-threaded (`EMULATORJS_THREADS=0`, `HAVE_THREADS=0`, `HAVE_CHD=0`).
- Patches `desmume_libretro.js` via `expose-content-io-asyncify.py` to expose `Module.retromContentIOAsyncify` and `Module.retromWhenAsyncifyDone`, suppress premature `MainLoop.resume()` while `Module.retromContentIOStartupPending` is set, and keep multi-iovec `doReadv` rewind-safe across Asyncify unwinds.

## Local commands

```bash
python3 .github/rpg-runtime/test-expose-content-io-asyncify.py
mkdir -p /tmp/desmume-candidate
.github/rpg-runtime/build-candidate.sh /tmp/desmume-candidate
```
