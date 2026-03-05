# CLAUDE.md — AI Assistant Guide for profanity-tron

## Project Overview

**profanity-tron** is a GPU-accelerated TRON (TRX) vanity address generator. It allows users to generate TRON wallet addresses that match specific prefix and/or suffix patterns. The project is a security-hardened fork of the original `profanity` tool, with fixes for known seed-generation vulnerabilities.

- **Language:** C / C++
- **GPU Acceleration:** OpenCL (cross-vendor), CUDA (NVIDIA)
- **Platforms:** Windows, Linux, macOS
- **License:** Mozilla Public License v2.0

---

## Repository Structure

```
tron/
├── README.md                  # Main documentation (Chinese + English)
├── LICENSE                    # MPL v2.0
├── CLAUDE.md                  # This file
├── download                   # Release download URL reference
├── 下载地址.txt               # Download link (Chinese)
├── .gitattributes             # Forces GitHub to report language as C++
├── screenshot/                # Documentation images
│   ├── demo.png               # Runtime screenshot showing speed
│   ├── gpu.png                # GPU device manager screenshot
│   ├── nvidia.png             # NVIDIA driver download screenshot
│   ├── vs.png                 # Visual Studio version selection
│   └── vs1.png                # Visual Studio component installation
└── [source files]             # C++ source (not committed to this repo;
                               #  distributed via Release ZIP)
```

> **Note:** The actual C++ source files (`Dispatcher.cpp`, `Mode.cpp`, `precomp.cpp`, `profanity.exe.cpp`, `SpeedSample.cpp`) and supporting headers (`Curl/`, `OpenCL/`) are distributed as release archives, not tracked in this documentation repository.

---

## Core Source Modules

| File | Responsibility |
|---|---|
| `profanity.exe.cpp` | Main entry point; CLI argument parsing |
| `Dispatcher.cpp` | GPU device orchestration; seed creation; OpenCL dispatch |
| `Mode.cpp` | Address matching mode configuration |
| `precomp.cpp` | Precomputed lookup tables for GPU computation |
| `SpeedSample.cpp` | Hash rate measurement and performance logging |

---

## Build Instructions

### Linux

```bash
# Prerequisites: CUDA driver + g++
g++ Dispatcher.cpp Mode.cpp precomp.cpp profanity.exe.cpp SpeedSample.cpp \
    -ICurl -IOpenCL -o profanity
```

### macOS

```bash
make
```

### Windows

Use **Visual Studio** with the Desktop C++ workload and CUDA tools installed. Build from the Visual Studio solution file included in the release ZIP.

---

## Running the Program

### Command-Line Interface

```
profanity[.exe] [OPTIONS]
```

| Parameter | Default | Description |
|---|---|---|
| `--help` | — | Show help |
| `--matching <file\|address>` | — | Pattern source: a `.txt` file or a single TRON address |
| `--prefix-count <n>` | 0 | Minimum prefix characters to match (max 10) |
| `--suffix-count <n>` | 6 | Minimum suffix characters to match (max 10) |
| `--quit-count <n>` | 0 (unlimited) | Stop after generating N matching addresses |
| `--output <file>` | stdout | Append results to file; format: `privatekey,address` |
| `--skip <index>` | — | Skip GPU device by index (use to exclude integrated GPU) |

### Usage Examples

```bash
# Basic: match against a pattern file
profanity.exe --matching profanity.txt

# Skip integrated GPU (device 0) and use discrete GPU
profanity.exe --matching profanity.txt --skip 1

# Save results to file
profanity.exe --matching profanity.txt --output result.txt

# Match 1 prefix + 8 suffix characters
profanity.exe --matching profanity.txt --prefix-count 1 --suffix-count 8

# Generate exactly 1 address matching a specific address pattern
profanity.exe --matching TUqEg3dzVEJNQSVW2HY98z5X8SBdhmao8D \
    --prefix-count 2 --suffix-count 4 --quit-count 1
```

### Matching File Format (`profanity.txt`)

Each line is a pattern. Two formats are supported:

```
TTTTTTTTTTZZZZZZZZZZ        # Match addresses ending in Z
TUqEg3dzVEJNQSVW2HY98z5X8SBdhmao8D  # Match first 10 + last 10 chars of this address
```

When a full TRON address is provided as a pattern, the tool automatically extracts the first 10 and last 10 characters as the matching target.

---

## Architecture & Key Design Decisions

### GPU Dispatch (Dispatcher.cpp)

- Central `Dispatcher` class manages one or more OpenCL devices
- Each `Device` has its own seed, command queues, and memory buffers
- Massive data parallelism: thousands of candidate addresses evaluated per GPU kernel invocation
- `SpeedSample` tracks and prints hashes/second periodically

### Seed Generation Security Fix

The original `profanity` had a critical vulnerability where seeds were too predictable. This project fixes it in `Dispatcher::Device::createSeed()`:

```cpp
// Four independent MT19937_64 generators seeded from std::random_device
std::random_device rd;
std::mt19937_64 eng1(rd()), eng2(rd()), eng3(rd()), eng4(rd());
std::uniform_int_distribution<cl_ulong> distr;

cl_ulong4 r;
r.s[0] = distr(eng1);
r.s[1] = distr(eng2);
r.s[2] = distr(eng3);
r.s[3] = distr(eng4);
```

The `profanity.exe_DEBUG` preprocessor macro forces a deterministic seed `(1,1,1,1)` — **never build with this flag for production use**.

### Mode System (Mode.cpp)

- Encapsulates the matching configuration (prefix/suffix lengths, target patterns)
- Passed into the `Dispatcher` to configure GPU kernel matching logic

---

## Development Notes

- **Reduce `-I` (iteration) value during debugging** to speed up startup significantly.
- **macOS may require `-w 1`** flag to generate correct private keys.
- **Skip integrated GPUs** with `--skip <index>` (usually index 0 or 1) to avoid incorrect address/key generation or crashes.
- Development and testing was done on **NVIDIA GeForce RTX 3080 + Windows 11**.

---

## Performance Reference

| GPU | Approximate Speed |
|---|---|
| NVIDIA RTX 3080 | ~220 million H/s |
| NVIDIA RTX 4090 | ~500–600 million H/s |

**Rough timing estimates:**
- 8-character suffix: may take hours to overnight
- 10-character suffix or combined prefix+suffix: may take multiple days

---

## Security Considerations

- This tool generates **real private keys**. Handle all output with care.
- Never transmit private keys over unencrypted channels.
- Always verify the generated address matches the printed private key before use.
- Consider multi-signing generated addresses for additional security.
- Only run binaries downloaded from the [official repository](https://github.com/sodasord/profanity-tron).
- The 2026 version removes the debug backdoor (fixed-seed mode accessible in prior versions) and addresses the seed vulnerability described in [Exploiting the profanity Flaw](https://medium.com/amber-group/exploiting-the-profanity-flaw-e986576de7ab).

---

## Git Workflow

- Main stable branch: `master`
- Feature/AI branches: `claude/<description>` prefix convention
- No CI/CD pipeline is configured in this repository

### Commit and Push

```bash
git add <files>
git commit -m "descriptive message"
git push -u origin <branch-name>
```

---

## What This Repository Does NOT Contain

- Unit tests or a testing framework
- A package manager manifest (no `package.json`, `requirements.txt`, `go.mod`, etc.)
- CI/CD pipeline configuration
- Database or persistent storage
- Environment variable configuration

---

## Related Projects

- [profanity-ether](https://github.com/sodasord/profanity-ether) — Same tool for Ethereum (ETH) addresses
- Original profanity project (upstream, has known security vulnerabilities — do not use)
