# Mr513 for TYT MD-UV380 / MD-UV390 / Retevis RT3S

Compact Mr513 (dark-green cards, caller ID/name on the main screen,
TX red / RX green, About "Fork version: MR513 V2.0 /
Responsible: Sean WW4EOC") for the 160x128 MD-UV380 family, in Sean's
RadioFoundry fork. Display style only — radio behavior, modes, tuning,
settings layout (one spare reserved bit) and codeplug handling are
upstream's, unchanged. No DM32 Pro/Dual/Trunk layouts, APRS map,
spectrum, dPMR or SSTV: those do not fit this panel/RAM and are not
claimed here.

## Exact model first — 5 W vs 10 W

MD-UV380 / MD-UV390 / RT3S come in 5 W and 10 W (Plus) versions and
each needs its own image. The wrong one leaves the screen dark and
switches the wrong transmit band filter. "Plus" on the label does not
by itself mean 10 W — check the radio's label/factory version.
Sean's radio is the **5 W** MD-UV380: use the `mr513-mduv380-5w-…`
artifact only. Never flash an MD-380 (single-band) image on it.

## Before flashing

1. Back up first: codeplug, then the whole SPI flash and internal
   flash through the RadioFoundry stub (`rfoundry backup`). Factory
   calibration lives in the SPI flash security registers.
2. DMR voice needs the radio's own AMBE codec merged in; RadioFoundry
   never ships it. Install through the RadioFoundry web installer /
   `rfoundry flash` flow that backs up and merges the codec — do not
   raw-write a codec-free `.bin` and expect DMR voice.
3. Flashing is through the TYT bootloader (PTT + SK1 held at power on)
   or the web flasher, per radiofoundry.org's install page for this
   radio.
4. First boot: check Home in the **Default** style, then
   **Settings → Display → Visual style → Mr513**. Night and High
   contrast themes keep their own colors and stand Mr513 down.

## Build

Two uploaded files in the fork, CI does the applying:

1. `patches/mr513-compact.patch` — shared 160x128 Mr513 style (same
   patch as the AT-D578UV build; About updated to MR513 V2.0).
2. `.github/workflows/mr513-mduv380.yml` — builds `BOARD=mduv380`
   (5 W) and `BOARD=mduv380 POWER=10w` (10 W), runs `stack-check`,
   uploads `mr513-mduv380-5w-<sha>` and `mr513-mduv380-10w-<sha>`.

Local equivalent: `git apply patches/mr513-compact.patch`, then
`make BOARD=mduv380` and `make BOARD=mduv380 stack-check`.

## Status

BETA — COMPILE ONLY until the workflow is green *and* Sean flashes the
5 W image and photographs Home (idle/RX/TX), dual watch, menus and
About on his MD-UV380. A green build proves compile/tests only.
Builder site label stays "UPSTREAM ONLY — MR513 PLANNED" until green,
then "BETA — COMPILE ONLY"; never READY before the on-radio check.

Note on the fork base: this patch is anchored to the fork's current
main (the base the D578UV stage-1 build went green on). Upstream core
has since reused `settings_t.reserved11` for Bluetooth flags, so do
not sync the fork to current upstream main without moving the Mr513
style bit first.
