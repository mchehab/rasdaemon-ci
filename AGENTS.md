# Instructions for rasdaemon-ci contributors

This repository provides functional and integration tests for rasdaemon. Read
`README.rst`, `docs/testing.rst`, and the relevant test plan (including
`tests/qemu/COVERAGE.md` when changing QEMU coverage) before editing. Follow
`.editorconfig` and the conventions of nearby code.

## Purpose and scope

- Validate rasdaemon features end to end where practical: confirm that the
  Linux kernel produces or reports the intended RAS event and that real
  rasdaemon detects, records, and reports it.
- Use synthetic guest events to cover the guest-visible path. Do not describe
  them as proof of host hardware, firmware, or physical-machine coverage.
- Keep tests opt-in when they need VM images, special host capabilities, long
  runs, or external services. Default unit tests must remain hermetic.
- Preserve existing work in the checkout. Inspect `git status` before editing;
  do not reset, clean, switch branches, or overwrite unrelated user changes.

## Human submission and DCO

Changes must be submitted by a human contributor. Each submitted commit must
include a `Signed-off-by:` trailer using the submitting person's real name.
That person must add their own sign-off, certifying the
[Developer Certificate of Origin 1.1](https://developercertificate.org/).
Never invent, copy, or add a sign-off on someone else's behalf. An LLM or other
automated agent cannot certify the DCO or submit changes for a human.

## End-to-end evidence

For each new feature that can be exercised in a VM, identify and verify the
complete event path:

1. Name the event producer and prerequisites, including kernel configuration,
   architecture, QEMU machine, firmware, and required privileges.
2. Trigger the event using a genuine QEMU, firmware, or guest-kernel mechanism.
   Do not fake production behavior by writing directly to tracefs or inserting
   rows into the database.
3. Verify that the guest kernel emits the expected trace event or other
   documented kernel interface.
4. Verify that real rasdaemon consumes the event and produces the expected
   observable result: daemon output, a database row, and/or a decoded
   `ras-mc-ctl` report, as appropriate.
5. Include negative behavior and capability checks where meaningful. Missing
   QEMU, firmware, kernel, or accelerator support should produce a clear skip
   reason, not a false pass.

For new rasdaemon features, add or update functional coverage here whenever
the feature can be tested end to end. Unit tests in the rasdaemon repository
remain useful for focused logic and failure cases; they do not replace this
integration coverage.

## Firmware injection and fuzzing

- When applicable, investigate EDK2/QEMU error injection to validate the
  firmware-to-kernel-to-rasdaemon path. Confirm that the selected QEMU build,
  machine type, EDK2 firmware, and guest kernel all support the mechanism
  before enabling the test.
- Where malformed or unusual firmware data could expose parser or robustness
  bugs, add bounded fuzzing or bad-BIOS simulation to the weekly CI. Use
  deterministic seeds or retain enough input and version metadata to reproduce
  failures. Run only in disposable guests with synthetic inputs.
- Keep unsupported paths explicitly documented. A QEMU capability probe or
  successful firmware injection alone does not prove that the kernel event
  reached rasdaemon.

## Isolation and safety

- Never inject errors into host hardware or write to host error-injection
  interfaces. All injection must target an isolated guest or an explicitly
  disposable test environment.
- Do not weaken host security settings, terminate unrelated processes, or
  perform destructive host operations.
- Use private guest communication channels and disposable overlays. Clean up
  only resources created and tracked by the test runner, including on failure.
- Keep dangerous rasdaemon actions disabled unless a test explicitly needs
  them and proves they are confined to the guest.

## Implementation and reporting

- Keep test names and results precise about architecture, accelerator, event
  source, and coverage limits. Distinguish KVM from TCG runs.
- Record relevant versions and capability decisions, and retain logs or
  machine-readable evidence on failure.
- Make CI skip unavailable optional prerequisites with an actionable reason;
  do not silently downgrade a required end-to-end assertion.
- Do not add large generated images or run lengthy VM/image workflows as part
  of ordinary unit-test targets.
- Report exactly which checks ran and their limitations. Do not claim a kernel
  event, rasdaemon record, injection path, or architecture was validated
  without the corresponding evidence.

Before submission, inspect the full diff, run focused tests and checks for the
changed runner or scenario, and check `git diff --check`. For VM tests, record
the QEMU and guest kernel versions, accelerator, event evidence, rasdaemon
result, and any unsupported steps or skips.
