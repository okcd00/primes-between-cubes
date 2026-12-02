# V2 proof artifact staging

Status: prepared in the internal environment; **not uploaded**. These files are not an offline mirror of all upstream dependencies.

- `final-435.ndjson.zst`: compressed C-line final export; SHA-256 `0b10ba39e2bc87666e38989f27006585581c505b235ef89ae126c9502c2177db`. Decompression and SHA-256 check exit 0; decompressed SHA-256 `735e5e714a835a0b05288f13dc6166cb03a8d66f32d538b8dbb955a6328c3cfe`, matching the independently verified export.
- `c-native-objects-and-challenge.tar.gz`: selected C-line native objects, `BoundSolution.olean`, and independent challenge export; SHA-256 `7d5280e0c2e407f0d355c3e744481e971e141a520c9e67345fdaf97d49f5ac12`. Archive contents were listed successfully. This is not a complete dependency cache.
- `c-verification-receipt.txt`: selected verification output, with local paths redacted; pending final review and upload. The native compilation transcript contains intermediate `NOT_RUN` fields; the separate completed audit is documented in `V2-RUN-REPORT.md`.

A-line build and its final export remain pending. No claim is made that the A-line artifacts have been archived.
