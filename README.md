# SigmaOS-checkupdates

Check for available package updates without installing. Inspired by Arch Linux `checkupdates` from `pacman-contrib`.

## Overview

`sigmaos-checkupdates` checks for available package updates without actually installing them. It simulates what `pacman -Sy` would find and reports which packages have newer versions available.

## Features

- **Update checking**: Check for available updates without installing
- **Verbose output**: Detailed information about updates
- **Custom database**: Support for alternate pacman database paths
- **Filtered output**: Show only required package updates

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Check for updates
sigmaos-checkupdates

# Verbose output
sigmaos-checkupdates --verbose

# Custom database path
sigmaos-checkupdates --dbpath /tmp/testdb

# Only required packages
sigmaos-checkupdates --unrequired
```

## Options

| Option | Description |
|--------|-------------|
| `-d, --dbpath <path>` | Use alternate pacman database path |
| `-u, --unrequired` | Only show updates for required packages |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) - System update manager
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
