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

## Commands

`sigmaos-checkupdates` — Package update checker.

- `list/download`

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — declared dependency
