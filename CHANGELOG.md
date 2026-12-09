# Changelog

## 0.1.1 — 2026-12-09 — experimental prerelease

* Version bump across DKMS (`PACKAGE_VERSION`), installer source path
  (`/usr/src/ax860i-native-0.1.1`), manifest version and DKMS commands. The
  driver, readout and sysfs ABI are unchanged.
* Upgrading from 0.1.0: the installer refuses to overwrite existing files, so
  remove 0.1.0 first using INSTALL.md "Recovery/removal" (with
  `dkms remove -m ax860i-native -v 0.1.0`), then stage and apply 0.1.1.
* Fix: the binder passed `--` to `fuser`. psmisc 23.x rejects that, printing
  usage on stderr with exit status 1, so the idle check refused every
  cp210x-owned interface as "TTY busy or idle check failed". In practice boot
  and hotplug binding never succeeded. `fuser` is now given only the TTY path,
  which is already constrained to `/dev/ttyUSB<n>`.
* The binder now waits up to 10 s for cp210x to create the TTY and its `/dev`
  node before refusing. It still fails closed and makes no unbind if the TTY
  does not appear.
* Tests: fuser expectations updated, plus a late-TTY regression test (40
  persistence tests).
* Confirmed on the development host by a manual binder start that took a
  cp210x-owned interface to a ready native snapshot. Cold boot remains
  unverified.

## 0.1.0 — 2026-10-22 — experimental prerelease

* Source-only curated native USB/hwmon driver, five-page DC power total and
  hidden raw AC-current slot; optional curve-estimate readout companion.
* Explicit-target DKMS build and no-overwrite, manifest-verified persistence
  installer; narrow binder with original-owner recovery and busy-TTY refusal.
* Self-contained offline tests; public install, recovery and limitation docs.
* Public provenance replaces private paths; independent copied scripts/tests/
  rules/config carry GPL-2.0-only SPDX notices. No behavior change to
  the installer/driver, no invented author, and no claim of legal clearance.
* Maintainer-authorized whole-release GPL-2.0-only licensing; public repository
  and GitHub Issues contact under mrphatphreakyphunkster-alt.
* Source publication performs no root installation, active-driver change or
  additional hardware test; this is not a production-ready or upstream release.
