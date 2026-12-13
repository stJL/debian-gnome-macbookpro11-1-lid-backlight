# AGENTS.md

## Project Purpose

This project provides lid-triggered backlight control for the 2013 13-inch Retina MacBook Pro (MacBookPro11,1) running Debian 13 (Trixie) with GNOME.

Its goals are to:

- Turn off the internal display backlight after the lid remains closed.
- Restore the previous brightness when the lid is opened.
- Keep the operating system running while the lid is closed.
- Preserve remote access to the running machine, including its existing GNOME desktop session.

The project is hardware-specific. The documented configuration has been tested on MacBookPro11,1. Do not assume other MacBook models, kernels, desktop environments, or distributions behave identically.

## Cross-Distribution Adaptation
Treat this repository as a reference implementation, not a universal installation recipe.

When working on other Linux distributions or hardware, understand the intended behavior and investigate the target environment before adapting the solution.

Reuse the underlying design principles, not blindly copied paths, commands, or configuration values.

The agent should independently identify distribution-specific differences and develop an appropriate solution while preserving the project's core objectives.

## Read Before Making Changes

Inspect the relevant existing files before proposing or making changes:

- `lid-backlight.sh`: Main lid-state and backlight-control script.
- `lid-backlight.acpi`: ACPID lid-event rule.
- `lid-backlight-boot.service`: One-shot boot-time lid-state check.
- `README.md` and `README.zh-TW.md`: Installation, configuration, test results, troubleshooting, and project notes.

Do not replace an existing implementation with a new design merely because another approach is more familiar. Prefer the smallest change that solves the explicitly requested problem.

## Important Implementation Details

### Backlight and ACPI Handling

- The current script uses `/sys/class/backlight/acpi_video0` as its backlight interface.
- Lid state is read from `/proc/acpi/button/lid/*/state`.
- ACPID invokes `/etc/acpi/lid-backlight.sh` when a lid event occurs.
- The script saves the previous brightness temporarily in `/run/lid-backlight-brightness`.
- Diagnostic messages are written to `/run/lid-backlight-debug.log`.
- Closing the lid waits 1 second and checks the lid state again before turning off the backlight.
- Opening the lid waits 0.3 seconds and checks the lid state again before restoring brightness.
- The boot-time systemd service runs the same script once, because ACPID only reacts to state-change events.

Preserve these state checks, timing behavior, brightness restoration, and boot-time handling unless the user explicitly asks to change them.

Do not silently change the backlight device path or assume it is portable to other hardware.

### Lid-Close Behavior: logind and UPower

Two separate Linux/GNOME behaviors are relevant:

- `systemd-logind` is configured to ignore lid closure so the machine does not suspend.
- UPower is configured with `IgnoreLid=true` so it does not report the closed-lid event to Mutter in a way that prevents activation of the built-in display panel and disrupts user-level Desktop Sharing.

On the tested MacBookPro11,1 setup, the UPower setting resolved the closed-lid Desktop Sharing problem while leaving the UPower service running.

**Important rules:**

- Do not disable, mask, or remove UPower as a proposed shortcut.
- Keep the UPower service active and preserve `IgnoreLid=true`.
- Do not remove the existing logind lid-ignore configuration.
- Do not confuse UPower/logind behavior with the ACPID backlight-control function.

The ACPID lid event handler remains responsible for turning the backlight off and restoring it.

### GNOME Remote Desktop

The project documents two distinct GNOME Remote Desktop modes:

- Port `3389`: System-level Remote Login, managed with `grdctl --system`, and uses a separate GDM login session.
- Port `3390`: User-level Desktop Sharing, managed in the logged-in user's session, and controls the already-running GNOME desktop.

They can coexist on separate ports. Do not describe them as mutually exclusive or treat their credentials, certificates, services, or session behavior as interchangeable.

Port `3390` is the primary way this setup accesses the existing GNOME desktop session.

Remote Desktop configuration is an optional companion setup. This repository does not install or manage the RDP services themselves.

Do not change RDP configuration, credentials, certificates, ports, or system/user services unless the user explicitly asks.

Do not infer that a client-specific connection issue means the underlying GNOME Remote Desktop service or lid-control implementation is broken.

## Safety and Change Boundaries

- Do not run privileged commands, install packages, change system configuration, restart services, reboot, or alter the user's machine without explicit user approval.
- Do not make destructive or broad changes such as replacing configuration files, removing existing services, or disabling system components without explaining the impact and obtaining approval.
- Do not modify unrelated display, graphics, kernel, ACPI, logind, UPower, or remote-access settings as speculative troubleshooting.
- Do not claim a fix is verified unless it has actually been tested on the target machine.
- Clearly distinguish documented behavior, confirmed test results, and hypotheses.
- Avoid unnecessary diagnostics or repeated tests when the relevant behavior has already been confirmed.
- Keep changes focused. Do not add dependencies, abstractions, scripts, services, or configuration layers unless needed for the requested task.

## Validation

For changes to the shell script or service files:

1. Review the complete affected files and their interactions.
2. Check shell syntax with `sh -n lid-backlight.sh` when the script changes.
3. Check systemd unit syntax with `systemd-analyze verify lid-backlight-boot.service` when the unit changes, where the tool is available.
4. Explain any hardware-dependent manual test that still needs to be performed.

Static checks do not prove that lid events or backlight control work on the physical MacBook.

Do not invent an automated test suite. The project currently relies on hardware-specific manual verification.

## Documentation Policy

- The README files are also the maintainer's technical notes. Do not shorten, reorganize, split, or remove material just to make them smaller.
- Do not add a mention or link to this `AGENTS.md` in either README. Agent instructions are intentionally kept separate from user-facing project documentation.
- If a documentation change is requested, preserve the existing structure and technical history unless the user asks otherwise.
- Keep `README.md` and `README.zh-TW.md` aligned when changing shared technical instructions.
- Preserve code commands, configuration values, port numbers, and caveats consistently.
- Do not edit either README as a side effect of an unrelated code change.

## Working Style

- Follow the user's requested scope; do not expand the task without asking.
- Explain important risks before proposing a potentially disruptive change.
- Prefer concise, actionable responses and minimal diffs.
- Do not commit, push, or create additional files unless the user explicitly requests it.
