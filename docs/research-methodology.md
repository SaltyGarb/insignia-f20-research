# Research Methodology and Safety

## Evidence discipline

Use wording that reflects the level of support:

- **Observed:** Direct command output, device property, or binary instruction.
- **Strongly supported:** Multiple observations support the interpretation.
- **Hypothesis:** Plausible but not verified.
- **Unknown:** Not established.

Preserve original command output in private notes. Sanitize excerpts before publication.

## Privacy

Do not publish:

- Full eMMC images or raw boot partition dumps
- Raw IDME blobs
- Serial numbers, MAC addresses, or device identity values
- Unlock codes, unlock certificates, or credentials
- Logs containing tokens, account identifiers, or other private data

Even technical-looking IDME fields may contain device-specific secrets.

## Device safety

- Prefer static binary inspection and read-only block-device reads.
- Do not use IDME commands that set or clear values during routine research.
- Do not toggle `force_ro` or write to boot partitions as part of routine investigation.
- Do not flash modified bootloader, boot, recovery, or vbmeta images without verified recovery and device-specific boot-chain understanding.
- Maintain verified backups, hashes, and a documented restoration procedure before any authorized write test.

## Reproducibility

For each new finding, record:

- Exact device and firmware version
- Command or binary-analysis method
- Relevant output or disassembly excerpt
- Hash of the analyzed file
- Confidence level and remaining caveats
