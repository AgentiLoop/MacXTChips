# MacXTChips

Swift models of peripheral chips and a SCSI target layer, extracted from MacXT. Requires Swift 6 and macOS 14 or later.

## Libraries

| Product | Module directory |
| --- | --- |
| `OpticalECC` | `OpticalECC` |
| `Z8530` | `Serial` |
| `MC68HC68T1Clock` | `Clock` |
| `Intel82077` | `Floppy` |
| `NCR53C90SCSI` | `SCSI` |
| `SCSITargetKit` | `Storage` |
| `MB8795Ethernet` | `Ethernet` |
| `Bt463RAMDAC` | `RAMDAC` |

Each directory retains its sources, tests, specifications, notices, provenance records and MIT license. Existing product names and imports are unchanged.

## Checkout layout

This repository uses a local-path dependency on the public sibling `../MacXTHost` for `EmulatorMedia`. No MacXT app checkout is required. Keep both repositories beside each other; this is not a URL-only SwiftPM dependency.

```text
workspace/
  MacXTHost/
  MacXTChips/
```

From this repository, run `swift build` or `swift test`. Optional hardware tests and benchmarks require their documented environment variables and are skipped by default.

## Status and provenance

Extraction changes repository ownership and paths, not chip behavior. The compatibility review is unfinished; extraction is not audit clearance or a claim of clean-room implementation. Module notices retain the history of source exposure and re-derivation. Optical-media field, root and layout assumptions remain unverified against a real NeXT optical disk. Other open compatibility questions remain tracked in MacXT's comparison documentation.

The `PROVENANCE.json` and `EXTRACTION.json` files describe historical module extraction baselines, not hashes of the current source. See each module's specifications and notices for subsequent changes.

## License

MIT; the root and per-module LICENSE files retain the copyright and permission notices.
