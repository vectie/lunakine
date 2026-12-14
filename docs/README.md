# LunaKine Documentation

This directory holds the contract, architecture, and engineering handoff notes for `vectie/lunakine`.

## Core Guides

- [README (English)](../README.md): Overview, bundle format, CLI commands, and Ascend 310P3 validation summary.
- [README (Chinese)](../README_CN.md): Chinese translation of the repository overview and usage notes.
- [Product Contract](PRODUCT_CONTRACT.md): Owned and excluded responsibilities, capability matrix, verification commands, and runtime boundaries.
- [Architecture](ARCHITECTURE.md): Package structure, data flow from portable bundle to compiled `.om` execution, native C boundary, and public interfaces.
- [Engineering Handoff](project/HANDOFF.md): Entry points, build and test commands, ABI/ASan checks, and operational caveats.

## Additional Repository References

- [Live Ascend Comparison](../tests/ascend_live/README.md): Build and run instructions for the 1,000-call hardware comparison diagnostic.
- [Agent Guide](../AGENTS.md): Repository implementation conventions and package isolation rules.
