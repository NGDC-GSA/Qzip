# Qzip

Qzip compresses FASTQ files into multi-member QZ archives, restores reads
and verifies archive integrity. It supports reference-free compression
(BWT and BIT2) and compression with a reference genome.

**Program:** Qzip v1.2.1<br>
**SDK Version:** Qziplib v0.1.2 (C ABI 3)<br>
**QZ Format Version:** 1.1.1<br>
**Platforms:** Linux, macOS and Windows<br>
**Architectures:** x86_64 (amd64) and arm64 (aarch64)<br>
**Author:** Xiaolong Zhang (xiaolongzhang2015@163.com)<br>
**Create Date:** 2024-09-09<br>
**Update Date:** 2027-01-02

## Build Requirements

- CMake 3.19 or later and a C11 compiler with pthreads support.
- GCC or Clang with glibc on Linux, Apple Clang on macOS 12 or later,
  or LLVM MinGW with UCRT and winpthreads on Windows.
- The bundled `qziplib/` directory, including the static libraries and
  tools for the target architecture.
- Python 3.9 or later for native tests (enabled by default) and model
  fitting. Use `-DBUILD_TESTING=OFF` to build the CLI without Python.

# 1. Description

`qzip encode` stores each FASTQ input as a separate archive member.
`qzip decode` restores one output file per member. Use `qzip info` to
inspect member metadata, `qzip valid` to check integrity and `qzip build`
to prepare a reference index.

> **Archive compatibility.** Qzip 1.2.1 reads and writes QZ format 1.1.1.
> Archives from Qzip >= 1.1.1 need no conversion. The streaming
> layout first appeared in 1.1.1-beta.1. For 1.1.0-beta.x and earlier
> archives, decode with the original version before recompressing.

**Upgrading from 1.2.0**

Existing command lines still work. The CLI now uses Qziplib 0.1.2.
With `-t N`, encoding, decoding and deep validation each reuse a fixed
pool of `N` workers and `N + 1` input slots across archive members. The
extra slot lets the reader prepare the next block while all workers
process their inputs.

For each member, encoding and decoding start a reader and a writer
alongside the workers. The writer consumes up to `N` pending results in
block order. Each worker keeps its output until the writer consumes it.
`valid --deep` starts only a reader alongside the workers and reports
each check as it finishes. Ordinary `valid` uses the SDK's own buffers.

**Upgrading scripts from 1.1.1**

- Remove `-s` / `--size` from `qzip encode` commands. Qzip 1.2.x rejects
  these options. BWT now uses fixed 64 MiB sub-blocks.
- Use `-b` / `--block` to set the target amount of uncompressed FASTQ data
  per block in any encoding mode. The default is 128 MiB. This setting is
  independent of the BWT sub-block size.
- Scripts parsing `qzip info` should read `QZ Format Version` in place of
  `Software Version Used`. Run `qzip info --help` to see the CLI and SDK versions.
- `qzip valid` reports archive totals on success. With `--deep`, it reports
  each completed block and restarts the count for each member.


# 2. Building


## 2.1 Dependencies

**Qziplib is bundled.** The source tree includes the complete Qziplib 0.1.2
SDK in `qziplib/`, including the measurement program, Python fitter and guides.
The SDK uses C ABI 3. Rebuild the CLI when upgrading the SDK.
Both source builds and release binaries work without a separate Qziplib
installation. CMake selects `qziplib/lib/<platform>/<arch>/` for the compiler
target. It checks the header, model, archives, program and Python files against
that target's `static.sha256`. Qzip pins the manifests and both guides in
`cmake/Qziplib.sha256`. Older SDKs without the complete tools will fail validation.

See [Build Requirements](#build-requirements) for supported toolchains.
Use one architecture per build directory. Linux release builds use Ubuntu
24.04. When building with `-DBUILD_TESTING=OFF`, skip the CTest command below.

## 2.2 Compilation

Run these commands from the Qzip source directory. Use a fresh build
directory for each target.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
(cd build && ctest --output-on-failure)
```

The build produces `build/qzip` and replaces `build/tools/` with files from the
selected SDK. Keep training inputs and outputs outside this generated directory.
The `qzip_tools`, `quality_order_block` and `complex_model` targets each
stage the complete set. Keep `complex_model.py` alongside its `quality_model/`
package. The fitter needs only the Python 3.9+ standard library.

Linux releases for amd64 and arm64 include two fully static executables,
`qzip` and `tools/quality_order_block`. To build a static CLI locally, install
the static glibc development libraries and configure with
`-DQZIP_FULLY_STATIC=ON`. The build copies the prebuilt sampler from the SDK
regardless of this option. The CLI runs independently of the sampler and Python.

For Windows cross-compilation set `CMAKE_SYSTEM_NAME=Windows`,
`CMAKE_SYSTEM_PROCESSOR` and `CMAKE_C_COMPILER` for LLVM MinGW.
Run cross-built binaries on the target system.

Installation and packaging are optional.

```sh
cmake --install build --prefix "$PWD/build/install"
(cd build && cpack -G TGZ)
```

Install just the tools with
`--component QzipTools`. Full installations and archives use `qzip-1.2.1`
and the same tools directory. Windows executables have an `.exe` suffix.
CPack emits `qzip-<platform>-<arch>.tar.gz`. Before extracting a downloaded
release, compare its SHA-256 with the digest shown on GitHub. Use the
versioned executable in place of `qzip` in the examples below.

For a native smoke test of an unpacked distribution, run
`python3 tests/cli.py /path/to/qzip-1.2.1 /path/to/tools` from the source
tree. The build, installation and binary package all include the training
guides in `tools/README_EN.md` and `tools/README_ZH.md`. For a small FASTQ with
multiple quality symbols, run the following from an unpacked package.

```sh
tools/quality_order_block --in reads.fq --min-sym 1 > samples.csv
python3 tools/complex_model.py --input samples.csv --dump > model.txt
printf '%s\n' reads.fq > inputs.list
./qzip-1.2.1 encode -l inputs.list -m BIT2 -c model.txt -o reads.qz
./qzip-1.2.1 valid --deep -i reads.qz
mkdir restored
./qzip-1.2.1 decode -i reads.qz -d restored
cmp reads.fq restored/reads.fq
```

## 2.3 Build Options

| Option                          | Default   | Description                                                                        |
|---------------------------------|-----------|------------------------------------------------------------------------------------|
| `BUILD_TESTING` | `ON` | Register native CLI and training smoke tests |
| `QZIP_FULLY_STATIC` | `OFF` | Pass `-static` to the Linux CLI linker. This option affects only the CLI. |
| `CMAKE_BUILD_TYPE`              | `Release` | `Release`: compile with `-O3`; `Debug`: compile with `-g -O0` for debugging       |
| `CMAKE_OSX_ARCHITECTURES`       | (host)    | Select one macOS target per build, e.g. `-DCMAKE_OSX_ARCHITECTURES=x86_64`            |
| `CMAKE_C_COMPILER`              | (default) | Cross-compile, e.g. `-DCMAKE_C_COMPILER=x86_64-w64-mingw32-clang` (Windows)          |



# 3. Usage

```
Usage: qzip <command> [options]
```

**Commands:**

| Command    | Description                                                        |
|------------|--------------------------------------------------------------------|
| `encode`   | Compress FASTQ file(s) into a compact QZ file                      |
| `decode`   | Decompress a QZ file back to FASTQ file(s)                         |
| `build`    | Build reference genome index files for reference-based compression |
| `info`     | Display header information of a QZ file                            |
| `valid`    | Validate the integrity of a QZ file                                |
| `view`     | Placeholder for viewing reads (not implemented)              |



## 3.1 Command: `encode`

Compress one or more FASTQ files (plain, gzip or bzip2) into a single compact QZ archive.

```
Usage: qzip encode [options]
```

### 3.1.1 Options Summary

| Option           | Argument | Description                                            |
|------------------|----------|--------------------------------------------------------|
| `-h`, `--help`   | —        | Print help information for the encode command          |
| `-l`, `--list`   | FILE     | **\[Required]** List of FASTQ file paths, one per line |
| `-o`, `--output` | FILE     | Optional QZ file path; defaults to standard output |
| `-b`, `--block`  | INT      | Target uncompressed FASTQ size per block in MiB, from 32 to 1024 in multiples of 32 (default 128) |

##### Reference-free Options (default)

| Option         | Argument | Description                                               |
|----------------|----------|-----------------------------------------------------------|
| `-m`, `--mode` | STRING   | Compression mode for sequences: `BWT` (default) or `BIT2` |

##### Reference-based Options

| Option        | Argument | Description                                |
|---------------|----------|--------------------------------------------|
| `-r`, `--ref` | FILE     | Prefix of the reference genome index files |

##### Other Options

| Option            | Argument | Description                                 |
|-------------------|----------|---------------------------------------------|
| `-t`, `--thread`  | INT      | Number of threads to use (default: `1`)     |
| `-v`, `--verbose` | —        | Show detailed encoding progress information |
| `-c`, `--complex` | FILE     | Custom quality complexity model file (default: embedded universal model) |

### 3.1.2 Option Details

#### \[-h \| --help]

Print the help information for the encode command and exit.

---

#### \[-l \| --list]

A text file (without header) containing absolute or relative paths of the FASTQ files to be compressed, one file per line.
Each path can be a regular file or a named FIFO. Qzip opens each input once, in list order. Use the `.gz` or `.bz2` suffix for compressed input; relative paths are resolved from the current working directory.

**Example:**
```
/home/user/data/sample1_R1.fastq.gz
/home/user/data/sample1_R2.fastq.gz
```

**Note:** Each input becomes a separate member in the QZ file. For multiple nonempty inputs, the first read IDs must match (up to the first space, `/`, `#` or newline), and the restored filenames must be distinct.

Empty files keep their place in the archive. A basename may contain at most
127 bytes. The collision check strips one lowercase `.gz` suffix. See
[FASTQ input](#51-fastq-input-format) for sequence, comment and newline handling.

---

#### \[-o \| --output]

Optionally specify the path of the output compressed QZ file. If `-o`/`--output` is omitted, Qzip writes the archive to standard output. When provided, the option requires an output file path. The recommended file extension is `.qz`. Progress, statistics and diagnostics go to standard error.

Use a separate output path. Qzip opens it for writing and can truncate an
existing file. On POSIX, it checks for aliases of the list and its FASTQ
inputs before opening the path. A read, compression or write failure leaves
an incomplete archive and returns a nonzero exit status. Check the exit
status before using the output. In Bash, use `set -o pipefail` for pipelines.

**Example:**
```
--output /home/user/data/sample.qz
```

```sh
qzip encode -l fastq_list.txt > sample.qz 2> encode.log
```

---

#### \[-m \| --mode]

The compression algorithm used for encoding DNA sequences within the FASTQ data. Two options are available:

| Mode   | Description                                                                                                                                                                              |
|--------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `BWT`  | **(default)** Burrows-Wheeler Transform followed directly by BCM context mixing. The BWT input is one numeric byte per base (A/C/G/T = 0/1/2/3), without MTF or four-base packing. |
| `BIT2` | A lightweight 2-bit encoding scheme. Faster and uses less memory, but produces larger compressed files compared to BWT.                                                                  |

**Default:** `BWT`

Starting with **1.1.0-beta.1**, sequence method ID `2` means BWT/BCM, replacing
the former BWT/MTF/RangeCode payload. Read-name method IDs and payloads have also
changed, so this archive compatibility break applies to all compression modes,
including BIT2 and reference-based archives.

**Notes:**
- This option is only applicable to **reference-free** compression. Do not combine `--mode` with `--ref`; use `--ref` alone to select reference-based compression.
- For computer or server with limited RAM, consider using `BIT2` mode.
- For compression tests where minimizing storage is the priority, use `BWT` mode.

---

#### \[-b \| --block]

Set the target amount of uncompressed FASTQ data per QZ block in any
encoding mode. The default is **128 MiB** (134,217,728 bytes). Use a
multiple of 32 from 32 to 1024, for example `-b 64` or `--block 64`.

Qzip counts all four lines of each normalized record, including `+\n` and
the other line endings. It closes a block after the first complete record
that reaches or crosses the target. The final block of each file can be
smaller. The compressed size depends on the data.

The BWT encoder uses a fixed internal sub-block size of 64 MiB, independent
of `--block`. When sharing archives with readers that use Qziplib's default
256 MiB block limit, keep the target below 256 MiB to leave room for the
last record.

---

#### \[-r \| --ref]

Enables **reference-based compression** by providing the prefix of the pre-built reference genome index files. The prefix is typically the same as the reference genome file name.

**Prerequisites:** Before using this option, you must first run `qzip build` to generate the three index files (`.pac`, `.bwt`, `.sa`) from the reference FASTA file.

**Example:**
```bash
# Step 1: Build the reference index
qzip build --ref GRCh38.fa
# This generates: GRCh38.fa.pac, GRCh38.fa.bwt, GRCh38.fa.sa

# Step 2: Compress with reference-based mode
qzip encode --list fastq_list.txt --output sample.qz --ref GRCh38.fa
```

**How it works:** Reads are aligned to the reference genome. Aligned reads are stored as compact alignment records (position + differences) rather than full sequences, resulting in significantly better compression for datasets with high mapping rates.

**Note:** All three index files (`.pac`, `.bwt`, `.sa`) must be present in the same directory as the reference file for compression to work.

---

#### \[-t \| --thread]

The number of compression workers, from 1 to 128. A separate reader fills
`N + 1` FASTQ input slots. Each worker has a codec context and
one output block. It returns the input as soon as compression finishes.
The writer consumes blocks and their statistics in input order before the
workers reuse those outputs. For example, `--thread 8` uses 9 input slots
and 8 output blocks. Workers share one read-only model and, in reference
mode, one full index. Each member drains before the next input opens.

**Default:** `1`

**Example:**
```
--thread 8
```

**Notes:**
- The SDK allocates workspace on demand. Each encoder has a budget of
  512 MiB plus four times the target block size (1 GiB by default).
  FASTQ caches, encoded blocks and indexes use additional memory.
  Reduce `--thread` or `--block` if memory is limited.
- A single batch keeps only one of the `N` workers busy. On POSIX, plain
  FIFOs support cancellable read-ahead for descriptors below `FD_SETSIZE`.
  Compressed FIFOs and larger descriptors wait for each block to be written
  before the next blocking read. A FIFO still requires a peer to open it
  and supply enough input for a batch or close the stream.

---

#### \[-v \| --verbose]

Qzip reports cumulative reconstructed FASTQ and compressed payload bytes
per member, excluding QZ headers. With `-v`, each block also reports name
field methods and sizes, stream sizes, the reference mapping rate when
applicable, and the quality method and PPM order when used.

**Default:** Disabled. Progress and final totals still go to standard error.

---

#### \[-c \| --complex]

The config file of the **quality complexity model**. Every block of quality scores is coded either with PPM at some order or with the plain range coder, and this file holds the fitted coefficients that make that choice. Name a model fitted for the sequencing platform being compressed to code its quality profiles the way that platform's data calls for.

**Default:** the universal model compiled into the executable. The binary runs from
any directory without a model file. Use `--complex` to select
a custom model; relative paths are resolved from the current working directory:

```bash
qzip encode --list fastq_list.txt --output sample.qz --complex model.txt
```

The selected model is loaded once before encoding starts. A custom file must
contain the whole model; a missing or malformed file stops the run with an error.
Omitting `--complex` always selects the embedded default.

The format is plain text: one keyword per line, blank lines and `#` comments ignored. It carries the four features the analyser measures, their mean and standard deviation, and one row per order from 2 to 16 — an intercept and one coefficient per feature:

```
feature h1 pd2 pd16 lag16
mean 1.393014214012e+00 8.882747944237e-02 8.941839125164e-03 6.197553858471e-01
std 1.267194490272e+00 4.566011639536e-02 6.041526531872e-03 2.888582751925e-01
order 2 1.355976254912e+00 1.290315428136e+00 -1.906038741098e-02 3.380905604260e-04 2.218224731162e-02
...
order 16 1.642077078741e+00 1.880646559385e+00 -7.163251990378e-02 -1.639836401130e-02 1.875553299121e-01
```

The encoder and measurement tool both use the default embedded by Qziplib.
The source tree includes a copy at `qziplib/share/qziplib/resource/universal.txt`.
To try a fitted model, pass the same text
file to `quality_order_block --model` and `qzip encode -c`. Decoding and
deep validation use the coding decisions already stored in the archive.


## 3.2 Command: `decode`

Decompress a QZ file back to the original FASTQ file(s).

```
Usage: qzip decode [options]
```

### 3.2.1 Options Summary

| Option           | Argument | Description                                                                     |
|------------------|----------|---------------------------------------------------------------------------------|
| `-h`, `--help`   | —        | Print help information for the decode command                                   |
| `-i`, `--input`  | FILE     | **\[Required]** Input compressed QZ file                                        |
| `-d`, `--dir`    | DIR      | **\[Required]** Existing output directory for decoded FASTQ file(s)             |
| `-r`, `--ref`    | FILE     | Prefix of the reference genome index (.pac) — required only for reference-based |
| `-t`, `--thread` | INT      | Number of threads to use (default: `1`)                                         |
| `-z`, `--gzip`   | —        | Output gzip-compressed FASTQ instead of plain FASTQ                             |

### 3.2.2 Option Details

#### \[-h \| --help]

Print the help information for the decode command and exit.

---

#### \[-i \| --input]

The path of the input compressed QZ file or named FIFO. Qzip reads it once.
Each block must pass both compressed and decoded checksums. The reader also
checks member totals, the next header when promised, and EOF after the last END.

**Example:**
```
--input /home/user/data/sample.qz
```

---

#### \[-d \| --dir]

Qzip restores members in archive order in an existing directory. A stored name
must be a basename. Qzip strips one trailing `.gz` and adds `.gz` when `-z` is
set. Each output closes before the next member opens. Existing files with the
same names are overwritten. A failed decode can leave earlier members and a
partial current file in place. Check the exit code before using the results.

**Example:**
```
--dir /home/user/data/decoded/
```

**Note:** The directory must exist before running the decode command. Use `-d`/`--dir`; decode no longer accepts `-o`/`--output`.

---

#### \[-r \| --ref]

Specifies the prefix of the reference genome index file (`.pac`) used during decompression of reference-based compressed QZ files. Unlike encoding, only the `.pac` file is required for decoding — the `.bwt` and `.sa` index files are not needed.

**Prerequisites:** This option is **only required** when the QZ file was compressed with the reference-based algorithm. You can check whether a QZ file was compressed with reference-based mode by running `qzip info`.

**Example:**
```bash
qzip decode --input sample.qz --dir ./out/ --ref GRCh38.fa
```

**Note:** If you omit `--ref` for a reference-based compressed file, Qzip cannot properly reconstruct the original sequences and will report an error.

---

#### \[-t \| --thread]

The number of block workers, from 1 to 128. A separate reader fills
`N + 1` compressed input slots. Each worker returns its slot
after decoding, before any gzip processing. The worker reuses its decoder
context, FASTQ cache and optional output packet after the writer consumes
the result in input order. For example, `--thread 16` uses 17 input slots
and 16 decoded caches. Larger thread counts increase peak memory, especially
with large BWT blocks.

**Default:** `1`

---

#### \[-z \| --gzip]

Workers gzip each decoded block independently at level 6. The output contains one
gzip stream per DATA block in archive order. As in earlier releases, a
member with no DATA blocks produces a zero-byte file even with `-z`.

**Default:** Disabled (output plain FASTQ, except stored `.bz2` members, which are restored as bzip2). With `--gzip`, a stored `name.fastq.bz2` becomes `name.fastq.bz2.gz` containing gzip-compressed FASTQ.

**Example:**
```
qzip decode --input sample.qz --dir ./out/ --gzip
```



## 3.3 Command: `build`

Build index files for a reference genome, required for reference-based compression.

```
Usage: qzip build [options]
```

### 3.3.1 Options Summary

| Option         | Argument | Description                                                      |
|----------------|----------|------------------------------------------------------------------|
| `-h`, `--help` | —        | Print help information for the build command                     |
| `-r`, `--ref`  | FILE     | **\[Required]** Reference genome in FASTA format (.fa or .fa.gz) |

### 3.3.2 Option Details

#### \[-h \| --help]

Print the help information for the build command and exit.

---

#### \[-r \| --ref]

The path to the reference genome file in FASTA format. Both plain (`.fa` / `.fasta`) and gzipped (`.fa.gz` / `.fasta.gz`) FASTA files are supported.

**Example:**
```
qzip build --ref /home/user/reference/GRCh38.fa
```

### 3.3.3 Output

Three index files are generated in the same directory as the input reference file:

| Index File  | Description                                                               |
|-------------|---------------------------------------------------------------------------|
| `<ref>.pac` | 2-bit packed reference sequence — required for both encoding and decoding |
| `<ref>.bwt` | Burrows-Wheeler Transform index — required for encoding only              |
| `<ref>.sa`  | Suffix Array index — required for encoding only                           |

Qzip skips a complete set of three index files. If any component is missing,
it builds the entire set in a temporary directory beside the FASTA before
replacing the incomplete set. Run only one builder per prefix at a time.



## 3.4 Command: `info`

Display the QZ format version, original file name, block count and compression mode for each archive member. The command scans each member through END to obtain final statistics and writes the complete report to standard output. The `Last Modify Time` field shows the member's encoding time in local time, e.g. `2026-12-31T16:29:45`. Compressed size counts only DATA payload bytes. Use `valid` to check payload integrity.

```
Usage: qzip info [options]
```

### 3.4.1 Options Summary

| Option           | Argument | Description                                       |
|------------------|----------|---------------------------------------------------|
| `-h`, `--help`   | —        | Print help information for the info command       |
| `-i`, `--input`  | FILE     | **\[Required]** Input compressed QZ file          |

### 3.4.2 Option Details

#### \[-h \| --help]

Print the help information for the info command and exit.

---

#### \[-i \| --input]

The path of the QZ file whose header information you want to inspect.

**Example:**
```
qzip info --input sample.qz
```

**Typical output includes:**
- QZ format version stored in each member (e.g. `V1.1.1` for Qzip 1.2.1)
- Original FASTQ file name(s)
- Number of blocks
- Compression mode (reference-free or reference-based)
- Compressed and uncompressed sizes, and compression ratio
- For reference-based archives, the reference basename, registry ID (0 if
  unspecified) and MD5 of the packed reference (`.pac`) used for decoding



## 3.5 Command: `valid`

Validate the structural integrity and (optionally) the data content consistency of a QZ file.

```
Usage: qzip valid [options]
```

### 3.5.1 Options Summary

| Option           | Argument | Description                                                                     |
|------------------|----------|---------------------------------------------------------------------------------|
| `-h`, `--help`   | —        | Print help information for the `valid` command                                  |
| `-i`, `--input`  | FILE     | **\[Required]** Input compressed QZ file                                        |
| `-r`, `--ref`    | FILE     | Prefix of the reference genome index (.pac) — required only for deep reference-based validation |
| `-d`, `--deep`   | —        | Perform deep data content consistency check (default: structure and compressed checksums)    |
| `-t`, `--thread` | INT      | Number of threads to use (default: `1`)                                         |

### 3.5.2 Option Details

#### \[-h \| --help]

Print the help information for the `valid` command and exit.

---

#### \[-i \| --input]

The path of the QZ file to validate.

**Example:**
```
qzip valid --input sample.qz
```

---

#### \[-r \| --ref]

Specifies the prefix of the reference genome index file (`.pac`) required for deep validation of reference-based compressed QZ files. Only the `.pac` file is needed; default validation does not require a reference.

**Prerequisites:** Only required with `--deep` when the QZ file was compressed with the reference-based algorithm. Check with `qzip info` if unsure.

---

#### \[-d \| --deep]

By default, Qzip checks the archive structure and the MD5 of each compressed
stream. With `--deep`, workers also decompress each block and verify the
stored MD5s of the reconstructed read names, sequences and quality scores.
`qzip decode` performs the same checks before writing a block.

**Default:** Disabled (structure and compressed checksums)

**Performance note:** Deep validation takes more time and memory because it
decodes every block.

---

#### \[-t \| --thread]

The number of validation workers, from 1 to 128. With `--deep -t N`, Qzip
uses a reader, N workers and `N + 1` input slots. For example, `--deep -t 1`
uses one worker and two slots, and `--deep -t 8` uses eight workers and
nine slots. Each worker reuses its own decoder context and FASTQ cache.
Workers return input slots as checks finish, before reporting progress.
Validation runs without a writer.

Deep validation reports each successful check on stderr. For example,
`validated: 3    block: 5` means that block 5 was the third block to pass
in this member. The count starts over for each member. Block numbers can
appear out of order. On failure, Qzip stops submitting work and reports
the earliest failing block in input order after outstanding checks finish.

Default validation uses the SDK's whole-file verifier, which manages its own
input buffers. It reads the archive once and reports the total member and
block counts on success. This applies to files and pipes at any thread count.

**Default:** `1`



## 3.6 Command: `view`

This command currently prints an under-development warning; viewing reads is not yet implemented.

```
Usage: qzip view [options]
```

### 3.6.1 Options Summary

| Option           | Argument | Description                                       |
|------------------|----------|---------------------------------------------------|
| `-h`, `--help`   | —        | Print help information for the view command       |
| `-i`, `--input`  | FILE     | **\[Required]** Input compressed QZ file          |

### 3.6.2 Option Details

#### \[-h \| --help]

Print the help information for the view command and exit.

---

#### \[-i \| --input]

The path of the QZ file to view. *(The parameter is accepted, but read viewing is not yet implemented.)*



# 4. Examples


## 4.1 Command: `encode`

### 4.1.1 Basic Compression (Reference-free, BWT mode)

Compress a pair of FASTQ files using the default BWT algorithm:

```bash
# Create a file list
cat > fastq_list.txt << EOF
/home/user/data/sample_R1.fastq.gz
/home/user/data/sample_R2.fastq.gz
EOF

# Compress
qzip encode --list fastq_list.txt --output sample.qz --thread 8
```

### 4.1.2 Fast Compression (Reference-free, BIT2 mode)

Use BIT2 mode for faster compression with lower memory usage:

```bash
qzip encode --list fastq_list.txt --output sample.qz --mode BIT2 --thread 8
```

### 4.1.3 Reference-based Compression (Best Compression Ratio)

First build the reference index, then compress using the reference:

```bash
# Step 1: Build index (one-time per reference)
qzip build --ref GRCh38.fa

# Step 2: Compress with reference
qzip encode --list fastq_list.txt --output sample.qz --ref GRCh38.fa --thread 8
```

### 4.1.4 Adjust FASTQ Block Size

Use a 64 MiB target per block to reduce memory usage.

```bash
qzip encode --list fastq_list.txt --output sample.qz --block 64 --thread 4
```


## 4.2 Command: `decode`

### 4.2.1 Decompress to Plain FASTQ

```bash
qzip decode --input sample.qz --dir ./decoded/ --thread 8
```

### 4.2.2 Decompress to Gzipped FASTQ

```bash
qzip decode --input sample.qz --dir ./decoded/ --gzip --thread 8
```

### 4.2.3 Decompress Reference-based QZ File

```bash
qzip decode --input sample.qz --dir ./decoded/ --ref GRCh38.fa --thread 8
```


## 4.3 Command: `build`

### 4.3.1 Build Reference Index

```bash
qzip build --ref /home/user/reference/GRCh38.fa
```


## 4.4 Command: `info`

### 4.4.1 Inspect QZ File Metadata

```bash
qzip info --input sample.qz
```


## 4.5 Command: `valid`

### 4.5.1 Quick Data Block Check

```bash
# No reference is required for the default structural/checksum check.
qzip valid --input sample.qz
```

### 4.5.2 Deep Content Check

```bash
# add option '--ref GRCh38.fa' for Reference-based QZ file
qzip valid --input sample.qz --deep --thread 4
```


# 5. Input and Output


## 5.1 FASTQ Input Format

Qzip accepts plain FASTQ (`.fastq`, `.fq`), gzip-compressed FASTQ (`.gz`) and bzip2-compressed FASTQ (`.bz2`, including concatenated streams) as input. Each FASTQ file should follow the standard four-line-per-read format:

```
@read_identifier
ACGTACGTACGT...
+
IIIIIIIIIIII...
```

For byte-for-byte restoration, use a name starting with `@` and at least
one following byte, a nonempty uppercase A/C/G/T/N sequence, a bare `+`
line, and one printable quality byte (ASCII 33–126) per base. Terminate
all four lines with LF, including the last record. The encoder accepts
records up to 8 MiB. The largest `--block` target leaves room for the
last complete record below the SDK's 2 GiB limit.

**Normalization changes the restored bytes.** Encoding uppercases A/C/G/T,
maps other accepted IUPAC symbols (including U) to N, discards text after
`+`, and converts CRLF to LF. Name annotations are preserved. Checksums and
byte counts describe the normalized records. Invalid symbols, missing final
LF, incomplete records and unequal sequence and quality lengths are errors.

## 5.2 QZ File Format

The compressed output file uses the `.qz` extension. Each member contains:

- **File header:** Stores the QZ format version, original file name, compression mode, and reference metadata. It contains no size or block-count fields.
- **Data blocks:** Each block contains independently compressed reads (sequences + quality scores + identifiers) and checksums, enabling parallel compression and decompression.
- **END block:** Stores final sizes and block count, and indicates whether another member follows.

The current version uses a streaming container layout
with a 1024-byte file header and one 512-byte block-header layout for both data
and END blocks. Header flags identify END and whether another member follows;
END carries the final member statistics. Encoding writes headers once; decoding,
validation, and `info` read members sequentially through END and check final
statistics. These QZ paths work with named FIFOs without seeking. The `!qzip`
magic is followed by the four format bytes (major, minor, stage, reserved).
FASTQ inputs are opened
once, and `encode` writes binary QZ data to stdout by default; use `--output FILE`
to write to a file. Use named FIFO paths for streamed input. On systems with
`/dev/stdin`, `decode -i /dev/stdin -d out` can also read a pipeline.

## 5.3 QZ File Integrity

After compression, you can verify the integrity of a QZ file using the `valid` command. Qzip stores internal checksums for each data block, enabling detection of file corruption or incomplete transfers.



# 6. Compression Modes Comparison


| Feature             | BIT2                           | BWT (default)                    | Reference-based                           |
|---------------------|--------------------------------|----------------------------------|-------------------------------------------|
| Compression Ratio   | Good                           | Better                           | Best                                      |
| Compression Speed   | Fast                           | Moderate                         | Moderate                                  |
| Decompression Speed | Fast                           | Moderate                         | Moderate                                  |
| Memory Usage        | Low                            | High                             | Moderate                                  |
| Reference Required  | No                             | No                               | Yes                                       |
| Best For            | Quick compression, limited RAM | Compression ratio tests (no ref) | Compression tests with a known reference |

## 6.1 When to Use Each Mode

- **BIT2:** When you need fast turnaround, have limited system memory, or the compression ratio is not the primary concern.
- **BWT:** When testing compression ratio without a reference genome.
- **Reference-based:** When testing compression with a known reference genome, such as human resequencing data.



# 7. Citation

If you find Qzip useful in your research, please cite the following article:

*To be added upon publication.*
