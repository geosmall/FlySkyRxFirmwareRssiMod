# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This project modifies FlySky RC receiver firmware to inject RSSI (Received Signal Strength Indicator) values into an unused channel (typically channel 14 or 8). This allows flight controllers running BetaFlight/iNav to read signal strength directly from channel data.

Supported receivers: IA6B, IA10B, X6B, IA6C, X8B, IA8X, A8S, 8A, X14S (plus Flit10 and RX2A Pro via compatible firmware).

## Build Commands

```bash
# Build all receivers (both ch14 and ch8 variants)
make

# Build specific receiver
make -C src/IA6B RSSI_CHANNEL=14
make -C src/IA6B RSSI_CHANNEL=8

# Clean
make clean
```

**Toolchain required:** `arm-none-eabi-gcc` (ARM Cortex-M0 bare-metal toolchain)

Output binaries go to `build/` directory as `{DEVICE}_rssi_ch{14|8}.bin`.

## Architecture

The modification works by patching original receiver firmware binaries:

1. **Original firmware** (`src/{DEVICE}/{DEVICE}_orig.bin`): Factory firmware extracted from receiver
2. **Hook insertion** (`hooks.s`): Assembly that redirects original function calls to our code
3. **RSSI injection** (`inject_rssi.c`): C code that reads signal strength and writes it to a channel
4. **Linker script** (`link.ld`): Places our code in unused flash space and defines entry points

### Two Receiver Categories

**Telemetry receivers** (IA6B, X6B, IA6C, X8B, IA8X, IA10B, X14S):
- Already have `get_signal_strength()` in original firmware
- Simple hook: call `inject_rssi()` which reads existing signal strength and patches channel buffer

**Non-telemetry receivers** (A8S, 8A):
- Must implement full RSSI measurement from scratch using A7105 radio chip SPI interface
- Additional functions: `measure_signal()`, `measure_noise()`, `calc_rssi()`, `get_signal_strength()`
- Uses 16-slot moving average for stable readings

### Key Memory Layout (per-receiver in link.ld)

- `.org_fw`: Original firmware loaded at flash base (0x08000000)
- `.text`: New code placed in unused flash region
- `.hook_*`: Hook instructions patched into original code locations
- External symbols: Addresses of original firmware functions to call

### Signal Strength Mapping

- Original value: 0-100 (0=best, 100=worst) based on SNR lookup table
- Output: Mapped to channel range [1000-2000] for flight controller compatibility
- SNR thresholds: >45dB = full signal, <7.8dB = lost signal

## Known Build Warning

With arm-none-eabi-gcc toolchain you may see:
```
warning: allocated section `.org_fw' not in segment
```

**This warning is benign.** The build output is correct.

### Root Cause

The build process uses objcopy to inject original firmware into an empty `.org_fw` section after linking:
```makefile
${OBJCOPY} ${FW_RSSI_ELF} --update-section .org_fw=${FW_ORIG} --set-section-flags .org_fw=alloc
```

The warning occurs because:
1. ELF files have two views: **sections** (for linkers) and **segments/PHDRs** (for loaders)
2. The `.org_fw` section is empty at link time, so it's not assigned to any program header segment
3. When objcopy sets `--set-section-flags .org_fw=alloc`, it marks the section as "should be loaded into memory"
4. But the section still isn't in any segment, which is technically malformed for ELF loaders

This doesn't affect the final firmware because we only use `-O binary` output, which ignores segment information entirely.

### Fix Options

To suppress only this specific warning while preserving other errors:
```makefile
${OBJCOPY} ... 2>&1 | { grep -v "allocated section .* not in segment" >&2 || true; }
```

A "proper" fix would require including the binary at link time via `TARGET(binary)` in the linker script, but this conflicts with the hook design where `.hook_*` sections must overwrite specific addresses within the original firmware space.
