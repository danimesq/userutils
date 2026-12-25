# Redox ARMv7 userspace porting notes

This document tracks validation of the Redox user and group utilities on
ARMv7-A / AArch32, initially targeting the Allwinner H3 / Cortex-A7 Orange Pi
One.

## Project scope

The utilities in this repository manage user and group information and include
interactive programs such as `login`, `su`, and `sudo`. The current manifest
uses Redox-specific crates including `libredox`, `redox_syscall`,
`redox-scheme`, and `redox_users`.

## Porting and validation checklist

- Build all utility binaries for the Redox ARMv7 target and review dependencies
  for pointer-width or architecture assumptions.
- Verify the AArch32 syscall and userspace ABI used by the Redox runtime.
- Exercise terminal and PTY behavior, password entry, user/group database
  access, privilege transitions, and process execution.
- Test `login`, `passwd`, `su`, `sudo`, and account-management commands in
  an ARMv7 QEMU image before validating on physical hardware.
- Confirm that package recipes install the ARMv7 builds and that the default
  shell/login configuration works on the target.

## Status

**Not yet validated for Redox ARMv7.** The presence of Redox-specific
dependencies does not by itself establish AArch32 compatibility.
