# Experimental WAL-index mapping backport

This branch adapts the approach in [Canonical dqlite PR #909](https://github.com/canonical/dqlite/pull/909) to the fixed-size mapping implementation and public API of libdqlite 1.18.2. Credit for the upstream fix belongs to its original authors. This is not a new fix for current upstream main or an official Canonical release.

## Change

When a connection requests a shared-memory region beyond its current mapped length, populate the skipped mappings in order instead of asserting that the request is contiguous. Update the mapped length after each successful mapping so normal cleanup can handle partial progress.

The regression checks an out-of-order request, repeated lookup, and 32 unmap/remap cycles with gaps up to region 16 and data preservation across remapping. The test identifier was made generic for this public contribution.

## Laboratory evidence

- The unmodified 1.18.2 implementation reproduced the assertion in `vfsMainFileShmMap`.
- The adaptation passed 435 C tests, with 12 tests skipped by the upstream static test configuration.
- After renaming the public test identifier, the complete static C suite was rerun and passed again (435 tests, 12 skips).
- The regression passed 100 repetitions before its identifier was renamed (3,200 unmap/remap cycles).
- Separate local integration tests exercised clean restart persistence and recovery after process exit without graceful database closure.

These are laboratory results on Ubuntu 22.04 under WSL2. They are not results from an operational deployment, and the branch has not been validated in a deployed environment. No claim is made that this change resolves all datastore locking, event-delivery, availability, or storage-performance failures.

## Remaining validation

Injected mapping failures, sanitizers, prolonged concurrent workloads, power-loss recovery, and deployment-specific compatibility remain to be tested. The appropriate maintenance target requires upstream maintainer review before proposing a backport for integration.
