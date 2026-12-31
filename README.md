# FileFetti

*A confetti cannon of little, varied test files for transfer checks.*

FileFetti is a small command-line tool written in [Blood](https://blood-lang.org) that fills a directory with lots of little binary files of varying sizes. Point it at a folder, send or sync that folder through the transfer path you are testing, and compare the result with the generated manifest.

- **Lots of little files, real variety.** The defaults make 100 files from 0 B to 64 KiB, mostly small with regular larger ones mixed in.
- **Deterministic.** The same seed and options produce byte-identical files and an identical manifest, wherever the pile lands.
- **Transfer-flavoured edge cases.** `--distribution boundaries` deliberately covers 0 B, 1 B, and sizes around powers of two (`2^k - 1`, `2^k`, `2^k + 1`).
- **Optional directory trees.** `--shards N` spreads files round-robin across `shard-00`, `shard-01`, and so on.
- **Verifiable.** Every run writes `filefetti.manifest` with each file's path, size, and BLAKE3 digest, unless `--no-manifest` is given.
- **Safe by default.** Existing generated files or an existing manifest are refused before anything is written. `--force` overwrites them; unrelated files are never touched.

## Requirements

- [Blood](https://github.com/anomalyco/blood) 0.0.28 (this package was developed and tested against 0.0.28; Blood is pre-1.0 and syntax changes between releases).
- Clang 16 or newer, as required by Blood for native builds. The build below uses the local Blood 0.0.28 toolchain at `~/.blood/bin`, whose wrapper sets `BLOOD_CPU=generic`.

No third-party packages are needed; FileFetti uses only the Blood standard library.

## Build and test

Simply install `blood` and build the binary:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"

blood check
blood test
blood lint
blood build filefetti.main -o ./filefetti
```

## Quick start

```sh
# The default pile: 100 files, 0 B..64 KiB, skewed toward small sizes, no subdirectories
./filefetti ./pile

# A bigger, faster pile: 500 files up to 2 MiB spread over 10 shard directories
./filefetti ./pile-500 --count 500 --max-size 2MiB --shards 10 --seed 7

# Transfer edge cases: 40 files from 1 KiB to 1 MiB at power-of-two boundaries
./filefetti ./edges --count 40 --min-size 1KiB --max-size 1MiB --distribution boundaries

# Replace an earlier pile non-interactively, with no summary output
./filefetti ./pile --force --quiet
```

A default run prints a short summary:

```text
filefetti: 100 files, 992 KiB (1015805 bytes) -> ./pile
  seed 4660, skewed, sizes 0 B..64 KiB, 1 shard
  manifest: ./pile/filefetti.manifest
```

## Options

```text
Usage: filefetti [OPTIONS] <TARGET>

Arguments:
  <TARGET>  Directory to fill (created if missing)

Options:
  -n, --count <COUNT>        Number of files to create [default: 100]
      --min-size <SIZE>      Smallest file: bytes, or a suffix such as 4KiB or 2MiB [default: 0]
      --max-size <SIZE>      Largest file: bytes, or a suffix such as 4KiB or 2MiB [default: 64KiB]
      --distribution <MODE>  How sizes vary: skewed, uniform, or boundaries [possible values: skewed, uniform, boundaries]
      --seed <SEED>          Seed for reproducible sizes and bytes [default: 4660]
      --shards <N>           Spread files round-robin across N shard-NN directories [default: 1]
  -f, --force                Overwrite existing generated files and manifest
      --no-manifest          Do not write filefetti.manifest
  -q, --quiet                Suppress the success summary
  -h, --help                 Print help
  -V, --version              Print version
```

### Sizes

`--min-size` and `--max-size` accept a whole number of bytes, optionally followed by a space and a suffix. Suffixes are case-insensitive and use powers of 1024:

| Suffix | Meaning |
| --- | --- |
| `B` | bytes |
| `K`, `KB`, `KiB` | 1024 bytes |
| `M`, `MB`, `MiB` | 1024² bytes |
| `G`, `GB`, `GiB` | 1024³ bytes |

Examples: `512`, `4K`, `4KiB`, `64 KiB`, `2MiB`, `1GB`. Fractions such as `1.5MiB` are rejected.

Limits: `--count` is 1..1,000,000, `--max-size` is at most 1 GiB (1,073,741,824 bytes), `--shards` is 1..`--count`, and `--min-size` may not exceed `--max-size`. File contents are held in memory while being hashed and written, so a single 1 GiB file needs roughly 1 GiB of available memory; the tool is still aimed primarily at piles of little files.

### Size distributions

| Mode | Behaviour |
| --- | --- |
| `skewed` (default) | Sizes are spread evenly across power-of-two buckets (clipped to the requested range), with a uniform choice inside the chosen bucket. About 1 in 16 files is empty when `--min-size 0`. The result is many tiny files and a steady supply of larger ones. |
| `uniform` | Every byte count in `[min-size, max-size]` is equally likely. |
| `boundaries` | First covers boundary sizes in range: the endpoints, 0, 1, 2, 3, and `2^k - 1`, `2^k`, `2^k + 1` for powers up to 1 GiB, in ascending order. Any remaining files are filled with skewed sizes. When the count is smaller than the boundary pool, evenly spaced boundaries across the pool are chosen (the largest one for a single file). |

## What gets written

### File names and shards

Files are named `fetti-0000.bin`, `fetti-0001.bin`, ... with zero-padded indices. The padding is at least four digits and grows with the count (`--count 10001` uses five digits).

- With `--shards 1` (the default), files sit directly in `<TARGET>`.
- With `--shards N` for `N > 1`, file `i` goes to `shard-XX/fetti-....bin`, where the shard number is `i mod N` and `XX` is zero-padded to at least two digits (and grows wider once there are more than 100 shards). Every shard directory is created and receives at least one file, because `--shards` cannot exceed `--count`.

### Determinism and file contents

File `i` (zero-based) gets its bytes from the SplitMix64 stream seeded with `splitmix_word(--seed, i)`, generated with `std.rand.stream_bytes`. Empty files are truly empty. Non-empty files contain pseudorandom, effectively incompressible bytes, which makes them useful for checking transfer speed and chunking without compression skewing the result. The stream is for test data generation, not cryptography.

Because the seed drives both the size choices and the bytes, the same FileFetti build, seed, and options produce byte-identical files and manifest in any target directory. The manifest deliberately contains no target path, so two piles can be compared directly:

```sh
./filefetti ./pile-a
./filefetti ./pile-b
diff -r ./pile-a ./pile-b
```

### Manifest (`filefetti.manifest`)

Unless `--no-manifest` is passed, a manifest is written at the root of the target directory. A real example from `--count 4 --min-size 0 --max-size 1KiB --distribution boundaries --seed 42`:

```text
# filefetti manifest v1
# seed 42
# distribution boundaries
# count 4
# min_size 0
# max_size 1024
# shards 1
# total_bytes 1166
path	size	blake3
fetti-0000.bin	0	af1349b9f5f9a1a6a0404dea36dcc9499bcb25c9adc112b7cc9a93cae41f3262
fetti-0001.bin	15	177c3ee732aa7f5b5ac0588ad04ed700478e1d97e800088446c1daf88efee871
fetti-0002.bin	127	a92e59acc6d927586cfb0b869e3b2acf2e5b21445e7391e555be1d2b5451aaa3
fetti-0003.bin	1024	e152204307320fee347237f337b8299aa532b529e964615d3b5c4df4ffb1764a
```

- Lines starting with `#` are metadata: seed, distribution, count, size bounds in bytes, shard count, and total payload bytes.
- `path	size	blake3` is the TSV column header. Data rows follow in file-index order.
- `path` is relative to the target directory and uses `/` separators, including inside shard directories.
- `size` is the exact byte length; `blake3` is the lowercase 64-character BLAKE3-256 digest of the file's bytes (the same digest shown by tools such as `b3sum`).

The digests are for checking that files arrived unchanged; they are not an authentication mechanism. Since the manifest lists every generated file, a successful transfer should leave both the files and the manifest byte-identical.

## Safety and exit codes

- Before writing anything, FileFetti checks every planned file path and the manifest path. If any exists and `--force` is not set, it fails without creating directories or modifying files. The pre-existing file is left untouched.
- `--no-manifest` skips the manifest check and write, so an older manifest left in the directory is ignored and preserved. That can leave stale metadata next to fresh files; use `--force` or a clean directory when you want a fresh manifest.
- `--force` overwrites generated file names and the manifest atomically, one file at a time. It does not delete unrelated files or extra stale generated files from a previous run with a different count.
- Unrelated files already in the target directory are left alone.
- Exit codes: `0` success, `1` I/O failure or an existing-file collision, `2` invalid command line or configuration.

## Repository layout

| File | Purpose |
| --- | --- |
| `package.blood` | Package manifest (`filefetti`, entry `filefetti.main`) |
| `filefetti.blood` | Pure core: settings, size parsing, validation, deterministic plan, byte/unit formatting, summary text |
| `generate.blood` | Filesystem writer: collision preflight, sharded directories, seeded file bytes, BLAKE3 manifest |
| `main.blood` | `@derive(cli.Command)` CLI definition, argv wiring, exit codes |
| `filefetti_tests.blood` | Pure tests for parsing, validation, planning, edge sizes, sharding, formatting and summaries |
| `generate_tests.blood` | In-memory (`MemFs`) and real temporary-directory tests for outputs, reproducibility, manifests and collisions |
| `main_tests.blood` | Captured-stdio tests for exit codes, summary/quiet output and collision messages |
| `README.md` | This guide |

## Testing

```sh
blood test      # all 29 tests
blood check     # type and ownership checks
blood lint      # style and soundness lints
```

The suite covers suffix parsing, configuration errors, CLI decoding, the 1 GiB size ceiling, seeded determinism, every size mode, boundary filtering, shard naming and padding, manifest contents and digests, empty-file hashing, collision preflight, overwrite, real-filesystem sharded writes, and process-style exit codes.
