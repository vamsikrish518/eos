# Getting Started with EoS

This guide takes you from zero to a running embedded application. Pick your path based on what hardware you have.

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **CMake** | ≥ 3.16 | Build system for eos and eboot |
| **Python** | ≥ 3.9 | Required for ebuild CLI |
| **GCC** (host) | ≥ 9.0 | For host builds and testing |
| **arm-none-eabi-gcc** | ≥ 10.0 | For ARM targets (nRF52, STM32) |
| **Git** | ≥ 2.0 | Clone the repository |

### Install prerequisites

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install cmake gcc g++ python3 python3-pip git
# For ARM targets:
sudo apt install gcc-arm-none-eabi
```

**macOS:**
```bash
brew install cmake python3 git
# For ARM targets:
brew install --cask gcc-arm-embedded
```

**Windows:**
```powershell
# Install via winget or download installers
winget install CMake.CMake Python.Python.3.12 Git.Git
# For ARM targets, download from https://developer.arm.com/downloads/-/gnu-rm
```

---

## Path 1: "I have an nRF52"

Best for: nRF52840-DK, nRF52832-DK, or custom nRF52 boards.

> **Status:** the commands below cross-compile, but the result is not yet a
> bootable image. The generic `arm-cortex-m4` toolchain links a plain ELF
> (`build/blink-gpio`) with no vector table or board linker script, and no
> `.hex` or `.bin` is produced. No nRF52 or STM32 board has been observed to
> boot EoS; the only board with recorded on-hardware runs is the ESP32
> ([`docs/process/STATUS.md`](docs/process/STATUS.md)). To run something today,
> use [Path 3](#path-3-i-just-want-to-try-it-no-hardware).

### 1. Clone the repository
```bash
git clone https://github.com/embeddedos-org/eos.git
cd eos
```

### 2. Build the blink example
```bash
cd examples/blink-gpio
cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE=../../toolchains/arm-cortex-m4.cmake \
  -DEOS_PRODUCT=iot
cmake --build build
```

### 3. What the build produces

`build/blink-gpio` is a 32-bit Arm ELF. Check it with:
```bash
file build/blink-gpio
```

It is not ready to flash: see the status note above. Flashing needs an nRF52
board port (startup code, vector table and a linker script for the part's
flash at `0x00000000`), which this repository does not have yet.

→ Next: run an example on the host ([Path 3](#path-3-i-just-want-to-try-it-no-hardware)),
or read [add eboot secure boot](#adding-eboot-secure-boot).

---

## Path 2: "I have an STM32"

Best for: STM32H743-Nucleo, STM32F4-Discovery, or custom STM32 boards.

> **Status:** the commands below cross-compile, but the result is not yet a
> bootable image. The generic `arm-cortex-m4` toolchain links a plain ELF
> (`build/blink-gpio`) with no vector table or board linker script, and no
> `.hex` or `.bin` is produced. No nRF52 or STM32 board has been observed to
> boot EoS; the only board with recorded on-hardware runs is the ESP32
> ([`docs/process/STATUS.md`](docs/process/STATUS.md)). To run something today,
> use [Path 3](#path-3-i-just-want-to-try-it-no-hardware).

### 1. Clone and build
```bash
git clone https://github.com/embeddedos-org/eos.git
cd eos/examples/blink-gpio

cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE=../../toolchains/arm-cortex-m4.cmake \
  -DEOS_PRODUCT=industrial
cmake --build build
```

### 2. What the build produces

As on the nRF52 path, `build/blink-gpio` is an Arm ELF linked at `0x8000`,
not at STM32 flash (`0x08000000`), and no `.bin` is written, so there is
nothing to flash yet. Board code exists for the STM32F407 Discovery
(`boards/stm32f407_discovery/`), but it has no recorded on-hardware run.

→ See the [STM32 quickstart guide](docs/quickstart-stm32.md).

---

## Path 3: "I just want to try it" (No Hardware)

Build and run on your development machine — no MCU needed.

### 1. Clone and build
```bash
git clone https://github.com/embeddedos-org/eos.git
cd eos/examples/blink-gpio

# The host build uses the POSIX HAL backend (hal/src/hal_linux.c)
cmake -B build -DEOS_PRODUCT=iot
cmake --build build
```

### 2. Run the example
```bash
./build/blink-gpio
```

Output (the example prints with `printf`; press `Ctrl+C` to stop):
```
[blink] Starting LED blink on pin 13
[blink] LED ON
[blink] LED OFF
[blink] LED ON
...
```

The host backend does not print GPIO changes itself: it drives
`/sys/class/gpio`, and does nothing for a pin the host has not exported.

### 3. Run the test suite
```bash
cd ../../
cmake -B build -DEOS_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

→ See the full [host build quickstart](docs/quickstart-host.md).

---

## Your First Application

Now that you have the toolchain working, let's write a real application.

### GPIO Blink + UART Echo

Create a new project:
```bash
# Option A: Using ebuild scaffolding (ebuild is a separate repository)
git clone https://github.com/embeddedos-org/ebuild.git
pip install -e ./ebuild
ebuild new my-app --template bare-metal --board nrf52
cd my-app

# Option B: Manual setup, next to your eos checkout
mkdir my-app && cd my-app
```

For Option B, create `CMakeLists.txt`. It builds EoS from your checkout and
links the HAL, which also provides the include paths:
```cmake
cmake_minimum_required(VERSION 3.16)
project(my-app LANGUAGES C)

# Path to your EoS checkout. The default assumes my-app/ sits next to eos/.
set(EOS_ROOT "${CMAKE_CURRENT_SOURCE_DIR}/../eos" CACHE PATH "EoS source tree")

add_subdirectory(${EOS_ROOT} ${CMAKE_BINARY_DIR}/eos)

add_executable(my-app main.c)
target_link_libraries(my-app PRIVATE eos_hal)
```

Create `main.c`:
```c
#include <eos/hal.h>
#include <stdio.h>

#define LED_PIN   13
#define UART_PORT 0

int main(void) {
    /* Initialize HAL */
    eos_hal_init();

    /* Configure LED as output */
    eos_gpio_config_t led = {
        .pin  = LED_PIN,
        .mode = EOS_GPIO_OUTPUT,
        .pull = EOS_GPIO_PULL_NONE,
        .speed = EOS_GPIO_SPEED_LOW,
    };
    eos_gpio_init(&led);

    /* Configure UART for debug output */
    eos_uart_config_t uart = {
        .port      = UART_PORT,
        .baudrate  = 115200,
        .data_bits = 8,
        .parity    = EOS_UART_PARITY_NONE,
        .stop_bits = EOS_UART_STOP_1,
    };
    eos_uart_init(&uart);

    const char *msg = "Hello from EoS!\r\n";
    eos_uart_write(UART_PORT, (const uint8_t *)msg, 17);

    /* Main loop: blink + echo */
    while (1) {
        eos_gpio_toggle(LED_PIN);

        uint8_t byte;
        if (eos_uart_read(UART_PORT, &byte, 1, 100) == 1) {
            eos_uart_write(UART_PORT, &byte, 1);  /* echo back */
        }

        eos_delay_ms(500);
    }

    return 0;
}
```

Build and run:
```bash
cmake -B build -DEOS_PRODUCT=iot
cmake --build build
./build/my-app
```

On the host this program runs but prints nothing: the host backend's UART
calls are stubs that discard writes and return no data (`hal/src/hal_linux.c`),
and GPIO goes to `/sys/class/gpio`. Use `printf` while developing on the host.
On an MCU the same calls go to the board's HAL backend.

---

## Adding eboot Secure Boot

Once your application works, add secure boot with eboot:

eBoot is a separate repository; its
[README](https://github.com/embeddedos-org/eBoot#readme) is the authoritative
build guide, and its `docs/board-ops-status.md` lists what each board port
implements. The eos + eBoot OTA path has not been validated end-to-end
([`docs/process/STATUS.md`](docs/process/STATUS.md)).

### 1. Build eboot for your board
```bash
git clone https://github.com/embeddedos-org/eBoot.git
cd eBoot
# Bring-up build: Debug compiles in the RFC 8032 test key. Never ship it.
cmake -B build/stm32f4 \
  -DEBLDR_BOARD=stm32f4 \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_TOOLCHAIN_FILE=toolchains/arm-none-eabi.cmake
cmake --build build/stm32f4 --parallel
```

This writes `build/stm32f4/ebldr_stage0.bin` and `eboot_firmware.bin`.
Without `-DCMAKE_TOOLCHAIN_FILE` the build uses the host compiler. With
`-DEBLDR_BOARD=nrf52` configuration currently stops: the nRF52 port has no
stage-1 linker script, and eBoot asks for `-DEBLDR_VERIFY_STAGE1=OFF`.

### 2. Generate flash layout
In your ebuild checkout, once `ebuild analyze` has written
`_generated/boot.yaml` (see [Using ebuild AI](#using-ebuild-ai)):
```bash
ebuild generate-boot _generated/boot.yaml --output-dir _generated
```

This produces:
- `eboot_flash_layout.h` — flash addresses for Stage-0, Stage-1, Slot A/B
- `eboot_linker.ld` — linker script placing firmware in the correct slot
- `eboot_pack.sh` — script to create a signed firmware image

### 3. Sign your application image
eBoot's signing tool is `tools/eos_sign.py` (it needs `pip install cryptography`):
```bash
cd eBoot
# Create a key pair (first time only):
# writes my-key_private.pem, my-key_public.pem and my-key_public.raw
python3 tools/eos_sign.py keygen --output my-key

# Sign your application binary (not the bootloader)
python3 tools/eos_sign.py sign --key my-key_private.pem \
  --input path/to/your-app.bin --output signed-fw.bin

# Check the result
python3 tools/eos_sign.py verify --key my-key_public.pem --input signed-fw.bin
```

A Debug eBoot trusts only the RFC 8032 test key, so it will not accept an
image signed with your key. For that, rebuild eBoot with
`-DEBLDR_PRODUCTION_KEY=<64 hex characters>`, the raw public key. Flashing
depends on the board and probe; see the eBoot README.

→ See the full [Integration Guide](docs/integration-guide.md) for the complete eos + eboot + ebuild workflow.

---

## Using ebuild AI

Describe your hardware in plain text, and ebuild generates all configs:

```bash
git clone https://github.com/embeddedos-org/ebuild.git
pip install -e ./ebuild

# Describe your hardware
ebuild analyze "nRF52840 BLE sensor with I2C temperature, SPI flash, 1MB flash, 256KB RAM"

# Generate a complete stripped-down project
ebuild generate-project \
  --text "nRF52840 BLE sensor with I2C temperature and SPI flash" \
  --output my-sensor-project
```

This generates:
- `board.yaml` — MCU, peripherals, memory map
- `boot.yaml` — flash layout, boot policy
- `eos_product_config.h` — `EOS_ENABLE_*` flags for your hardware
- `eboot_flash_layout.h` — flash addresses for bootloader

→ See the full [EoS AI Guide](https://github.com/embeddedos-org/ebuild/blob/master/docs/eos_ai_guide.md) in the ebuild repository.

---

## What's Next?

| Goal | Guide |
|------|-------|
| Explore more examples | [examples/](examples/README.md) |
| Understand the architecture | [docs/architecture.md](docs/architecture.md) |
| Choose a product profile | [Choosing a Profile](docs/choosing-a-product-profile.md) |
| Full API reference | [API Reference](docs/api-reference.md) |
| Troubleshooting | [FAQ & Common Issues](docs/troubleshooting.md) |
| Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) |
