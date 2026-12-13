# 🚀 EoS — Getting Started

## Prerequisites

- **CMake** ≥ 3.16
- **C compiler** (GCC, Clang, or MSVC)
- **Ninja** (recommended) or Make

## Building EoS

```bash
# Clone the repository
git clone https://github.com/embeddedos-org/eos.git
cd eos

# Configure and build
cmake -B build -G Ninja
cmake --build build

# Run tests (optional)
cmake -B build -DEOS_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build
```

The build produces the `eos` command-line tool at `build/cmd/eos/eos`
(`build/cmd/eos/eos.exe` on Windows). The steps below call it `eos`; either
use the full path or add `build/cmd/eos` to your `PATH`:

```bash
export PATH="$PWD/build/cmd/eos:$PATH"
```

## Your First Project

### 1. Create a project directory

```bash
mkdir my-embedded-project
cd my-embedded-project
```

### 2. Create `eos.yaml`

```yaml
project:
  name: my-project
  version: 0.1.0

workspace:
  backend: ninja
  build_dir: .eos/build

toolchain:
  target: aarch64-linux-gnu

packages:
  - name: zlib
    version: 1.2.13
    build:
      type: cmake

system:
  kernel:
    provider: kbuild
  rootfs:
    provider: eos
    init: busybox
    hostname: my-device
```

### 3. Build

```bash
# Build all packages
eos build

# Build complete OS image
eos system

# Preview what would happen (dry run)
eos system --dry-run
```

### 4. View project info

```bash
eos info
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `eos build` | Build all packages |
| `eos system` | Build a complete Linux OS image (kernel + rootfs + image) |
| `eos firmware` | Build an RTOS firmware image |
| `eos hybrid` | Build a hybrid system (Linux + RTOS) |
| `eos add <pkg>` | Add a package to `eos.yaml` |
| `eos clean` | Remove build artifacts |
| `eos info` | Show project info, resolved dependencies and toolchain |

Common options: `-c <file>` (config file, default `eos.yaml`), `-n` /
`--dry-run`, `-v`, `-j <N>`, `--no-docs`. Run `eos help` for the full list.

## Cross-Compilation

`toolchains/` has toolchain definitions for these targets:

- **ARM64** (`aarch64-linux-gnu`)
- **x86_64** (`x86_64-linux-gnu`)
- **RISC-V 64** (`riscv64-linux-gnu`)
- **Arm Cortex-M** (`arm-none-eabi`) and **Cortex-R5** (`arm-none-eabi-r5`)

The `eos` tool also recognises `arm64` and `x86-64` spellings. Any other
target is treated as the host (`toolchains/src/toolchain.c`).

Set your target in `eos.yaml`:

```yaml
toolchain:
  target: aarch64-linux-gnu
```

## Next Steps

- Read the [Architecture Guide](architecture.md)
- Read the [UI / LVGL Integration Guide](ui-guide.md)
- Explore the [demo-linux example](https://github.com/embeddedos-org/eos/tree/master/examples/demo-linux)
- Check the [board definitions](https://github.com/embeddedos-org/eos/tree/master/boards) for supported targets
