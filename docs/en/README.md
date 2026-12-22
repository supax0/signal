<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# signal

**Process signals and graceful shutdown**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Lets a program receive a stop request (Ctrl+C or a termination signal) at a moment it chooses, and send signals to other processes. No code runs inside a signal handler.

## Features

- Wait for a stop signal, or check for one without waiting
- Send a signal by name to a process or to a process group
- Read and set process groups
- Conversion between signal names and the system's numbers

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add signal
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `signal` | `إشارات` | Stop signals, sending signals and process groups |

## Notes

- Stop signals work on Linux, Android, FreeBSD and macOS. Elsewhere, including Windows, the functions report that they are unsupported.
- Block the stop signals at the start of the program, before it creates any thread.

## License

[MIT](../../LICENSE)
