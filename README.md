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
