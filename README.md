# Node.js for Wii Linux PPC32

Prebuilt Node.js 22.23.4 for Wii Linux PPC32 big-endian.

This project distributes a standalone `node` executable. It does not require
building Node.js on the Wii.

## Current Build: `jit-r6`

`jit-r6` comes in two variants, built from the same source. Node.js itself is
unchanged at 22.23.4.

| Variant | ICU | Binary | Download | For |
|---|---|---|---|---|
| `node-v22.23.4-wii-ppc32-jit-r6` | no | 76 MB | 25 MB | Wii |
| `node-v22.23.4-wii-ppc32-jit-r6-icu` | full | 116 MB | 42 MB | Wii U |

The ICU variant has not been tested on a Wii, which has only 74 MB of RAM.

Changes since `jit-r5`:

- **Fixes a rare crash in every program that uses WebAssembly, including `fetch`.**
  A branch reaches 32 MB, and `jit-r5` did not build the long-distance jump table
  for WebAssembly functions. When a module's code ended up in two regions further
  apart than that, the process died with a segmentation fault. It depended on
  where the kernel placed the memory: one crash was seen in regular testing.
- Packages whose JavaScript glue assumes a little-endian host now work, for
  example `sql.js`. See [WebAssembly](#webassembly) for how.
- 64-bit `Atomics` and 64-bit WebAssembly atomics are atomic across threads. In
  `jit-r5`, four threads updating one value a million times lost thousands of
  updates.
- The ICU variant adds `Intl`, `String.prototype.normalize`, Unicode property
  escapes, and `TextDecoder` with `fatal: true` or legacy encodings.

It runs with **V8 JIT enabled**, including the Sparkplug baseline tier, and
with the fast API call fix from `jit-r3`.

The 750CL (Broadway) CPU is missing instructions that V8's PPC backend assumes,
and V8 removed its PPC 32-bit code paths in 2024. This build restores those
code paths and substitutes the missing instructions in the code generator,
rather than working around the symptoms in JavaScript.

The binary SHA-256 is recorded in `SHA256SUMS.node-v22.23.4-wii-ppc32-jit-r6`
and `SHA256SUMS.node-v22.23.4-wii-ppc32-jit-r6-icu`.
The complete source change against the 22.23.4 tarball is
`patches/node-v22.23.4-wii-ppc32-jit-r6.patch`; the numbered patches describe
the individual changes.

This repository distributes a tested binary and the patches used to produce it.
It does not claim a fully reproducible upstream Node.js cross-build.

## Install on an Unreliable Network

The `chunks` branch contains the gzip-compressed executable split into 1 MB
chunks. Clone metadata only, retrieve the installer, then let it fetch and
verify each chunk separately:

```sh
git clone --depth 1 --filter=blob:none --no-checkout --branch chunks https://github.com/tanpang-dev/node-wii-ppc32.git node22-chunks
cd node22-chunks
git show HEAD:install-jit-from-chunks-r6.sh > install-jit-from-chunks-r6.sh
chmod 755 install-jit-from-chunks-r6.sh
./install-jit-from-chunks-r6.sh /root/node22-jit-r6
```

For the ICU variant, run
`./install-jit-from-chunks-r6.sh --icu /root/node22-jit-r6` instead.

The installer retries each missing chunk, verifies every chunk, verifies the
combined gzip file and the final executable, then runs a self-test. It does not
replace the system Node.js installation.

## Verification

`jit-r6` was validated on the same two consoles as `jit-r5`: the variant without
ICU on both, the ICU variant on the Wii U only. "Same results" means the same as
Node.js on an Apple silicon Mac.

- 64-bit atomics with four threads, in `Atomics` and in WebAssembly, checking for
  lost updates and torn reads: one million iterations on the Wii U and 20,000 on
  the Wii, no errors
- WebAssembly code spread over regions 40 MB apart by a test library, which
  crashes `jit-r5` every time
- Every typed array method and every `Atomics` operation on WebAssembly memory,
  same results
- 13 npm packages that use WebAssembly, on the Wii U. 12 give the same results
  with the ICU variant: `sql.js`, `anki-apkg-export`, `brotli-wasm`, `hash-wasm`,
  `quickjs-emscripten`, `web-tree-sitter`, `opusscript`, `tiktoken`, `resvg`,
  `yoga-wasm-web`, `sqlite-wasm` and `cjs-module-lexer`. Without ICU,
  `brotli-wasm`, `tiktoken` and `resvg` fail. `es-module-lexer` 3 fails on both
- On the Wii: `sql.js`, `hash-wasm`, and `fetch` to a local server
- The `jit-r5` instruction, `Math.sqrt`, unaligned float and `crypto` checks, on
  both variants
- ICU variant: `npm install` of a real package; date, number, collation,
  normalization and Shift_JIS checks, same results

Startup is about 3% slower than before the typed array change (652 against
641 ms on the Wii U). `sql.js` inserting and querying 3,000 rows takes about 7
seconds on the Wii U and 17 to 22 seconds on the Wii.

`jit-r5` was validated on Wii Linux (PowerPC 750CL, 729 MHz, 74 MB RAM) and on
Wii U Linux (Espresso, 2 GB RAM). "Same results" below means the same as Node.js
on an Apple silicon Mac.

- Every WebAssembly 1.0 numeric instruction, sign extension, saturating
  conversion, load and store: 207 checks, same results on both consoles
- 32-bit, 64-bit, 8-bit and 16-bit WebAssembly atomics
- `Atomics` on every typed array, with four threads updating the same words.
  On the Wii this ran with fewer iterations, because the full run is too slow
- `Math.sqrt` over the whole exponent range, same results
- Unaligned floats, no errors. `DataView`: 12 million iterations on the Wii and
  29 million on the Wii U. WebAssembly: 6 million and 15 million
- `crypto`, `zlib`, Brotli, `Buffer`, BigInt, 300,000 fast API calls
- Wii U only: `npm install` of a real package, `fetch` over HTTPS, 200
  consecutive POST round trips, and the `hash-wasm` npm package

The generated builtin code was checked with `objdump`: of 693,776 instructions, the
only ones the 750CL lacks are vector saves (`lxvx`, `stxvx`), which are skipped
at run time on a CPU without them.

Speed on the Wii U is about the same as `jit-r4`. A floating-point benchmark
was about 4% slower, and resident memory is about 4 MB higher.

`jit-r4` was validated on Wii Linux (PowerPC 750CL, 729 MHz, 73 MB RAM):

- `node --version` is `v22.23.4`, V8 `12.4.254.21-node.57`, OpenSSL `3.5.9`
- `npm install` of a real package with npm 10.9.0
- `Buffer` hex/base64/UTF-8 conversion, including multi-byte and 100 KB buffers
- `Math.sqrt`, `floor`/`ceil`/`round`/`trunc`, int/float conversion in hot loops
- BigInt arithmetic, `Atomics` on `BigInt64Array`, `DataView` endianness
- `crypto`: SHA-256, HMAC, `randomBytes`, EC key generation, sign/verify
- HTTPS against a live API
- TurboFan `switch` jump tables and regular expressions
- 300,000 fast API calls and 20,000 module resolution stats

The generated builtin code was checked with `objdump`. The check missed `isel`:
`jit-r4` contains 450 of them, which the Linux kernel emulates.

Steady-state timings are in the same range as `jit-r3`, with one exception:
the regular expression benchmark measured 516 and 971 ms against 295 and
277 ms for `jit-r3`. The Wii was near its memory limit during these runs, so
treat the numbers as rough.

`jit-r3` was validated on the same hardware:

- Node.js startup, `npm 10.9.0`, `npm install` of a real package
- `Buffer` hex/base64/UTF-8 conversion, including multi-byte and 100 KB buffers
- `Math.sqrt`, `floor`/`ceil`/`round`/`trunc`, int/float conversion
- BigInt arithmetic, `Atomics` on `BigInt64Array`, `DataView` endianness
- `crypto`: SHA-256, HMAC, `randomBytes`, EC key generation, sign/verify
- HTTPS against a live API, running as a long-lived service
- TurboFan optimization of hot loops, `switch` jump tables, and regular
  expressions

The generated builtin code was checked with `objdump`: 654,056 instructions
contain none that the 750CL lacks.

It is an ELF32 PowerPC big-endian executable. Hardware behavior outside this
environment remains a separate compatibility concern.

## Measurements

Steady-state, same machine, `jit-r2` versus `jitless-r2`:

| Benchmark | jit-r2 | jitless-r2 |
|---|---|---|
| Arithmetic loop, 3,000,000 iterations | 221 ms | 2739 ms |
| Regular expression, 50,000 matches | 245 ms | 684 ms |
| Integer array sort, 50,000 elements | 336 ms | 490 ms |
| JSON round trip, 2,000 objects | 115 ms | 108 ms |
| `Math.sqrt` | works | SIGILL |

Resident memory is comparable (35 MB versus 33 MB). Startup is slower with JIT
enabled, roughly 2-4 seconds against roughly 2 seconds.

## Sparkplug

`jit-r2` adds the Sparkplug baseline compiler, which `jit-r1` did not have.

V8 only dispatches its PPC baseline assembler for `V8_TARGET_ARCH_PPC64`, so
PPC32 fell through to `#error Unsupported target architecture`. That looks like
a missing port, but it is not: `baseline-assembler-ppc-inl.h` is written in
terms of pointer-width operations, and its eleven explicit 64-bit uses already
lower to `lwz`/`stw` on PPC32. Adding PPC32 to the two dispatch conditions is
the entire change.

Baseline code is about **1.8x faster than the interpreter** here, measured with
`--no-opt` at both 1,000 and 10,000 calls per function. In practice the
difference does not show, because hot code reaches TurboFan either way:

| | jit-r2 | `--no-sparkplug` |
|---|---|---|
| Steady state, request-shaped workload | 236 ms | 232 ms |
| First phase, including compilation | 1540 ms | 925 ms |

Sparkplug compiles on the main thread, and at 729 MHz that costs a few
milliseconds per function. Short-lived processes lose; long-lived ones break
even. It is enabled because it makes the tier structure correct, not because it
is faster.

## Fast API Calls

Fast API calls let TurboFan call a C++ function directly instead of going
through the generic API path. The callback receives `v8::Local<T>` **by value**:

```cpp
int32_t FastInternalModuleStat(Local<Object> unused, Local<Object> recv,
                               const FastOneByteString&,
                               FastApiCallbackOptions&);
```

Under the PPC32 SysV C++ ABI a pointer-sized class type is not passed in a
register. It is passed by invisible reference: the caller stores a copy and
passes its address. V8 knows this -- it is `ABI_PASSES_HANDLES_IN_REGS == 0` in
`codegen/ppc/constants-ppc.h`, and the slow path in `builtins-ppc.cc` adds the
extra indirection.

The fast API call argument setup did not. `GraphAssembler::AdaptLocalArgument`
builds one level, which is correct on x86-64 where a `Local<T>` value *is* the
handle slot address, but one level short on PPC32. The callee then dereferenced
the tagged value as if it were a handle slot:

```
lwz r29,0(r4)     ; recv.val_ -- should be a slot address
mr  r4,r29        ; this
lwz r3,0(r4)      ; *this -- dereferences the tagged value
clrrwi r3,r3,19   ; rounds it to a 512 KB boundary
bl  MemoryChunk::GetHeap   ; SIGSEGV once that address is unmapped
```

This is why it was non-deterministic: reading a tagged value as an address is
harmless while it happens to land in a mapped region. Measured crash points
ranged from 80,000 to 290,000 calls.

The fix separates the two uses. `AdaptLocalValue` keeps the single level, for
places that want the handle contents such as the `FastApiCallbackOptions::data`
field. `AdaptLocalArgument` adds the second level on PPC32 only. The nested
form is also GC-safe: only the inner slot holds a tagged value and is tracked,
while the outer slot holds its fixed address.

Verified on hardware: 300,000 fast API calls complete, and `npm install`
succeeds without `--no-turbo-fast-api-calls`.

## Patches

| Patch | Contents |
|---|---|
| `0001-v8-ppc32-restore.patch` | Restores V8's PPC 32-bit code paths (shifts, multiply/divide, zero extension, memory operations, C linkage ABI, SIMD guards) and substitutes the instructions the 750CL lacks: `fsqrt`, `fcfid`/`fctidz`, `fri[mpzn]`, `popcnt`. Also adds `Int32Pair` and `Word32AtomicPair` instruction selection. |
| `0002-v8-ppc32-sysv-abi.patch` | Restores the PPC32 Linux SysV stack linkage constants. Without this, `JSEntry` saves the link register into the wrong slot of its caller's frame and JavaScript execution crashes immediately. |
| `0003-v8-simulator-32bit-host.patch` | Lets the PPC simulator compile on a 32-bit host, which is required because V8 builds its host tools with `-m32` when the target is PPC32. |
| `0004-v8-snapshot-header-endianness.patch` | The startup snapshot header is little-endian while its payload is target-endian. Makes the header accessors explicitly little-endian so they do not follow the target byte order. |
| `0006-v8-enable-sparkplug-ppc32.patch` | Adds PPC32 to the two Sparkplug dispatch conditions and enables the feature. Eleven lines, most of them comments. |
| `0007-v8-fast-api-call-ppc32-abi.patch` | Passes `v8::Local<T>` to fast API callbacks the way the PPC32 SysV C++ ABI expects. Without it, `npm install` crashes non-deterministically. |
| `0005-build-cross-and-openssl-ppc.patch` | Cross-build configuration, and the missing OpenSSL `linux-ppc` branch. Without it, the arch selection falls back to `linux-x86_64` and bakes `-DL_ENDIAN` into a big-endian target. |
| `0008-node-skip-wasm-flags-ppc32.patch` | Skips the WebAssembly feature flags Node passes to V8 at startup since 22.12. WebAssembly is disabled on PPC32, and V8 rejects the unknown flags with `bad option`. |
| `0009-enable-webassembly-ppc32.patch` | Enables WebAssembly, replacing `0008`: PPC32 jump tables, TurboFan in place of Liftoff, and little-endian 64-bit atomics. Also fixes 8/16-bit atomics, `extsw`, float to unsigned conversion, unaligned floats, `isel` and `sqrt` of very small numbers. |
| `0010-icu-atomic64-wasm-fixes-ppc32.patch` | Builds far jump tables for WebAssembly functions, makes 64-bit atomics atomic across threads, treats typed arrays on WebAssembly memory as little-endian, and makes `configure.py` pick big-endian ICU data when cross-compiling for PPC32. |

The numbered patches `0001`-`0007` were written against 22.11.0 and apply to
22.23.4 unchanged.

## WebAssembly

WebAssembly is enabled since `jit-r5`. V8's baseline WebAssembly compiler,
Liftoff, is not ported: its PPC implementation assumes an i64 fits in one
register. Every function is compiled by TurboFan instead, so large modules take
longer to start.

WebAssembly memory is little-endian, but typed arrays such as `Int32Array` use
the CPU's byte order, which is big-endian here. Much JavaScript glue, including
Emscripten's, ignores this. Since `jit-r6`, 16-bit and wider typed arrays created
on such a buffer read and write little-endian, and `Atomics` accepts them. This
takes effect when a program first touches the `WebAssembly` global, and at
startup in worker threads. Arrays on ordinary buffers keep the CPU's byte order,
with one exception: a `Uint32Array` on a buffer that starts with the WebAssembly
magic number is also little-endian, because Emscripten checks the magic number
that way. Set `NODE_WASM_NATIVE_ENDIAN_VIEWS=1` to turn all of this
off, for example for code that already swaps bytes itself.

Known limits:

- These little-endian arrays are `Proxy` objects. Element access is slower,
  about 5 microseconds for a read and a write on the Wii U. `ArrayBuffer.isView`
  returns `false` for them and `structuredClone` rejects them.
- In programs that use WebAssembly, and in worker threads, `Atomics` calls on
  ordinary arrays take about 0.1 microseconds longer on the Wii U.
- A `Uint16Array` created with an explicit byte offset keeps the CPU's byte order,
  because `cjs-module-lexer` and `es-module-lexer` 1 swap bytes themselves.
- Code in a separate `vm` context, such as Jest tests, does not get the change.
- **SIMD is not supported.** The CPU has no suitable instructions.
  `es-module-lexer` 3 needs SIMD. Version 1 works.
- 64-bit atomics use one lock for the whole process, because the CPU has no
  64-bit atomic instruction. They are not atomic between processes, and a
  non-atomic write to the same address can be lost.
- WebAssembly breakpoints in the debugger do not work. They need Liftoff.

## Previous Builds

`node-v22.23.4-wii-ppc32-jit-r5` is the same Node.js version, without ICU and
without the `jit-r6` changes. It can crash when WebAssembly is used. Its installer is `install-jit-from-chunks-r5.sh`.

`node-v22.23.4-wii-ppc32-jit-r4` is the same Node.js version without
WebAssembly. Its installer is `install-jit-from-chunks-r4.sh`.

`node-v22.11.0-wii-ppc32-jit-r3` is the same port on Node.js 22.11.0. It lacks
the upstream security fixes since then. Its installer is
`install-jit-from-chunks-r3.sh`.

`node-v22.11.0-wii-ppc32-jit-r1` is the same port without Sparkplug. Its
installer is `install-jit-from-chunks.sh`.

## Previous Build: `jitless-r2`

`node-v22.11.0-wii-ppc32-jitless-r2` remains available for comparison. It must
be run with `--jitless`, and it crashes on `Math.sqrt`. Its installer is
`install-bufferfix-from-chunks.sh` and its Buffer patch is
`patches/0001-ppc32-buffer-fallback.patch`.

## Legacy Build

The original release asset `node22-ppc32-20260717` remains available for
compatibility testing. Do not replace the system Node.js installation.

```sh
sha256sum node22-ppc32-20260717
chmod 755 node22-ppc32-20260717
./node22-ppc32-20260717 --version
```

## License

Node.js is distributed under the MIT License. See [LICENSE](LICENSE).
