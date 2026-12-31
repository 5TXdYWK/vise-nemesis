# Binary patches

No source is kept in this repo, so fixes are applied directly to `nemesis.asi`.

## v1.0.0 — ambush gate always blocked

- Original SHA-256: `FCCD9377D09DF4999F698E3511AE16370AC10A775C4F7D998BD444E2C2B798AB`
- Patched SHA-256: `7846537B6D1018A5C7CB7791847B47EA743EADC7EBAD94158086155746804673`
- Offset in file: `0x1079C` (VA `0x18001139C`), 6 bytes `0F 85 E7 00 00 00` → `90 90 90 90 90 90`

The ambush scheduling gate at `0x1800111D0` rejected every attempt while
`SCRIPT::DOES_SCRIPT_EXIST(0xB63FE7D7)` returned true. `0xB63FE7D7` is the GTA VI
mission framework program, which is loaded during normal free roam, so the gate
blocked ambushes permanently. "Reset cooldowns" only moved `next_attempt` to
now + 2s, so it never helped. The failed `jne` is noped so the gate no longer
rejects on that check; the loading/fade/cutscene/menu checks remain.
