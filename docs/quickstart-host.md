# Quickstart: Host Build (No Hardware Required)

Build and test EoS on your development machine — Linux, macOS, or Windows. No MCU needed.

---

## Why host build?

- **Explore the API** without buying hardware
- **Run unit tests** to verify EoS kernel and services
- **Develop application logic** before targeting real hardware
- **CI/CD** — run automated tests on any build server

The host build uses the **host HAL backend** (`hal/src/hal_linux.c` on Linux
and macOS, `hal/src/hal_win32.c` on Windows). It does not simulate
peripherals: most calls are stubs that succeed and do nothing (see
[How the host build works](#how-the-host-build-works)). Examples print their
own progress with `printf`.

## Prerequisites

```bash
# Ubuntu/Debian
sudo apt install cmake gcc g++ git

# macOS
brew install cmake

# Windows (with Visual Studio or MinGW)
winget install CMake.CMake
```

---

## Step 1: Build an example

```bash
git clone https://github.com/embeddedos-org/eos.git
cd eos/examples/blink-gpio

cmake -B build -DEOS_PRODUCT=iot
cmake --build build
```

## Step 2: Run it

```bash
./build/blink-gpio
```

Output:
```
[blink] Starting LED blink on pin 13
[blink] LED ON
[blink] LED OFF
[blink] LED ON
...
```

Press `Ctrl+C` to stop.

## Step 3: Run the full test suite

From the root of your `eos` checkout (`cd ../..` from `examples/blink-gpio`):

```bash
cmake -B build -DEOS_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build --output-on-failure
```

---

## Try the other host examples

Three examples build on a Linux host today. `blink-gpio` and `uart-echo`
produce programs you can run (`uart-echo` waits for input that the host UART
stub never delivers); `ble-sensor` compiles but, by design, links no host
binary because the kernel has no host port. The others do not build yet; [`examples/README.md`](https://github.com/embeddedos-org/eos/blob/master/examples/README.md)
lists each one's status.

```bash
cd examples   # from the root of your eos checkout

for example in blink-gpio uart-echo ble-sensor; do
  echo "=== Building $example ==="
  cd $example
  cmake -B build -DEOS_PRODUCT=iot
  cmake --build build
  cd ..
done
```

## How the host build works

| HAL function | Linux / macOS (`hal_linux.c`) | Windows (`hal_win32.c`) |
|-------------|------------------------------|-------------------------|
| `eos_gpio_init(cfg)` | Exports the pin through `/sys/class/gpio`; returns `-1` if that fails | No-op, returns `0` |
| `eos_gpio_write(pin, val)` | Writes `/sys/class/gpio/gpio<pin>/value`; does nothing for a pin that was not initialised | No-op |
| `eos_gpio_read(pin)` | Reads the sysfs value; `false` for a pin that was not initialised | Returns `false` |
| `eos_uart_write(port, data, len)` | Stub: discards the data, returns `0` | Stub: discards the data, returns `0` |
| `eos_uart_read(port, buf, len, timeout)` | Stub: returns `0` (no data) | Stub: returns `0` (no data) |
| `eos_delay_ms(ms)` | `nanosleep()` | `Sleep()` |
| `eos_get_tick_ms()` | `clock_gettime(CLOCK_MONOTONIC)` | `GetTickCount64()` |

SPI and I2C are stubs on both backends. On a desktop Linux machine, sysfs GPIO
usually does not exist or needs root, so `eos_gpio_init()` returns `-1` and
GPIO calls do nothing.

## Moving to real hardware

When you're ready to target an MCU:

1. Install the cross-compiler (`arm-none-eabi-gcc`)
2. Add `-DCMAKE_TOOLCHAIN_FILE=../../toolchains/arm-cortex-m4.cmake` to your cmake command

Your application code stays the same — only the build command changes. The
result is a cross-compiled ELF, not yet a flashable image: no Cortex-M board
port in this repository has been observed to boot (see
[`STATUS.md`](https://github.com/embeddedos-org/eos/blob/master/docs/process/STATUS.md)).

## Next steps

- Pick a board: [nRF52](quickstart-nrf52.md), [STM32](quickstart-stm32.md), [RPi4](quickstart-rpi4.md)
- Create a project: `ebuild new my-app --template bare-metal --board generic`
- Read the [API Reference](api-reference.md)
