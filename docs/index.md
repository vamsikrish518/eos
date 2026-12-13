# EoS Documentation

EoS is an embedded OS framework written in C11: a small RTOS kernel, a
hardware abstraction layer (HAL), a driver framework, and networking,
power-management and runtime-service libraries. It builds on Linux and macOS
hosts and cross-compiles for bare-metal MCUs.

The project is **Experimental**. What works today, with the evidence for each
subsystem, is recorded in
[`docs/process/STATUS.md`](https://github.com/embeddedos-org/eos/blob/master/docs/process/STATUS.md).
In short: host builds and the unit tests pass; Cortex-M builds cross-compile
but have not been run; the ESP32 is the only board with recorded on-hardware
runs.

## Start here

- [Getting Started](getting-started.md) — build EoS and the `eos` tool, then a first project
- [Host quickstart](quickstart-host.md) — run an example and the test suite with no hardware
- [Choosing a product profile](choosing-a-product-profile.md) — what `EOS_PRODUCT` selects
- [Troubleshooting](troubleshooting.md)

## Reference

- [API reference](api-reference.md) — the most-used calls; the full API is generated with `doxygen Doxyfile`
- [Architecture](architecture.md) — present state verified from code, planned state marked
- [Architecture decision records](adr/README.md)

## Project

- [README](https://github.com/embeddedos-org/eos#readme)
- [Contributing](https://github.com/embeddedos-org/eos/blob/master/CONTRIBUTING.md)
- [Security policy](https://github.com/embeddedos-org/eos/blob/master/SECURITY.md)
- [Changelog](https://github.com/embeddedos-org/eos/blob/master/CHANGELOG.md)
