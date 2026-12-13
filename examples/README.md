# Examples

Example applications for EoS. They are not part of the root build: each one
with a `CMakeLists.txt` adds the EoS tree with `add_subdirectory()` and is
built on its own. The three with only an `eos.yaml` are project files for the
`eos` command-line tool.

## Build one

From the root of your `eos` checkout:

```bash
cd examples/blink-gpio
cmake -B build -DEOS_PRODUCT=iot
cmake --build build
./build/blink-gpio
```

On the host, examples run against the host HAL backend, which does not
simulate peripherals (see
[`docs/quickstart-host.md`](../docs/quickstart-host.md#how-the-host-build-works)).

## Status

Host build (and, where a binary is produced, a run) checked on 12 Dec 2026 on Ubuntu 24.04 (GCC 13.3, CMake 3.28) with
`cmake -B build -DEOS_PRODUCT=iot && cmake --build build`, against `master`
at `d094fe4`. No example has been run on a microcontroller.

| Example | What it shows | Host build |
|---------|---------------|------------|
| [`blink-gpio`](blink-gpio/) | GPIO toggle loop — the simplest application | Builds and runs |
| [`uart-echo`](uart-echo/) | UART read/echo loop | Builds and runs; never echoes, because the host UART read stub returns no data |
| [`ble-sensor`](ble-sensor/) | I2C temperature read, CRC, BLE advertising | Compiles only, by design: an object library with no host binary, because the kernel has no host port (see its `CMakeLists.txt`) |
| [`multitask-rtos`](multitask-rtos/) | Kernel tasks, mutexes, queues | Fails to link: `eos_port_init_stack` (no kernel port for the host) |
| [`secure-ota`](secure-ota/) | OTA update with image verification | Fails to link: `eos_port_init_stack` (no kernel port for the host) |
| [`multicore-amp`](multicore-amp/) | Dual-core AMP with shared memory and IPIs | Fails to compile: multicore types such as `eos_spinlock_t` are not visible under the `iot` profile |
| [`posix-app`](posix-app/) | POSIX compatibility layer | Fails to compile: EoS's `pthread_t` conflicts with the host's `<pthread.h>` |
| [`hmi-panel`](hmi-panel/) | Industrial HMI button panel | Fails to compile: its `CMakeLists.txt` does not add the include path for `eos/hal.h` |
| [`watchface`](watchface/) | Smartwatch watchface | Fails to compile: its `CMakeLists.txt` does not add the include path for `eos/hal.h` |
| [`ui-touchscreen`](ui-touchscreen/) | LVGL touchscreen UI | Needs LVGL (`lvgl.h`), which is not in this repository |
| [`demo-linux`](demo-linux/) | `eos.yaml` for a Linux image | No C code; `eos info` and `eos build --dry-run` succeed |
| [`industrial-gateway`](industrial-gateway/) | `eos.yaml` for a gateway image | No C code; `eos info` and `eos build --dry-run` succeed |
| [`motor-controller`](motor-controller/) | `eos.yaml` for a motor-control firmware | No C code; `eos info` and `eos build --dry-run` succeed |

The failures above are build problems in the examples, not in the
documentation; they are listed here so that a reader knows which examples to
start from.
