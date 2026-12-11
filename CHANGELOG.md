# Changelog — Mr513 for the AnyTone AT-D578UV (GD version)

This fork adds **Mr513**, a dark-green card-style display, to RadioFoundry
core for the AnyTone AT-D578UV mobile radio. It is a display change only:
radio behavior, modes, settings, and codeplug handling are upstream's,
unchanged. The stock Default style stays available, and you switch between
them on the radio under **Settings → Display → Visual style**.

**Radio: AT-D578UV / PRO, GD version only** (GD32F303, built until
mid-2022). The AT version (AT-D578UVIII Plus) takes a different build and
this image will not run on it.

Mr513 at a glance, sized for the 578's 160×128 screen:

- Zone line, big channel name card (shows the caller on DMR receive),
  RX/TX frequency bars, timeslot/color-code chips, and an S-meter.
- Single watch and dual watch (A/B panes) both in the Mr513 look.
- Transmitting keeps the same cards, with red accents and a TX timer.
- Menus, lists, and Quick settings carry the dark-green theme; fallback
  screens keep themed colors. Night and High-contrast themes keep their
  own colors.
- English; the style name is never translated.

Newest first.

## Unreleased — display fixes carried over from the DM-32UV Mr513

Not yet built or tested; this section moves under a dated heading only
after a green build.

- Large text now stays in Mr513: big name card, target a step up,
  secondary rows trimmed. Dual panes go large too.
- Transmit-denied stays in the cards with amber accents and the reason
  on the name card (dual: amber pane, NO badge). Locked keeps the cards
  with an amber accent.
- The hotspot screen is carded in Mr513 (state card, frequency bar,
  last call). No menu entries added or moved.
- P25 NAC reads `---` when none is heard and `ANY` for any-NAC, never
  `000`/`F7E`, on the Mr513 chips and the stock home chips.
- The Visual style row dims under the Night and High-contrast themes,
  which stand Mr513 down, instead of looking active.

## First build — December 10, 2026

- **Mr513 compact introduced** for the D578UV: the DM-32UV Mr513 look scaled
  down to 160×128, with a Default/Mr513 choice in Settings → Display →
  Visual style. Older saved settings read as Default; no settings layout
  change.
- This fork is stock RadioFoundry core plus two files: the Mr513 patch
  (`patches/mr513-compact.patch`) and a build workflow that applies it in CI
  and builds the `d578uv` board. Upstream's release workflow skips this
  board because it is marked "testing," not "stable."
- First build completed green on December 10, 2026.

Status: **not yet flashed or tested on a radio.** On-radio spacing,
contrast, and meter feel are unverified.

## Before you flash

- **Check GD_Ver.** Open the version screen in the radio's menu. It must say
  **GD_Ver**. If it says AT_Ver, stop — wrong radio for this build.
- **Have the stock AnyTone firmware file on hand first** (the vendor .spi
  for your model). That file is your way back. The factory update mode
  (hold MENU + EXIT, reconnect power) is never overwritten by this firmware,
  so a radio that doesn't start can still be restored to stock that way.
- The GD build is **in testing** upstream: FM, DMR voice/data, P25/NXDN
  voice, dual watch, and GPS work; air-band AM needs the KTMicro receiver
  some radios don't carry. Expect rough edges that are core's, not Mr513's —
  test the Default style first, then Mr513, to tell them apart.
- The codeplug is RadioFoundry format, not AnyTone CPS. Back up your stock
  codeplug with the vendor CPS before flashing if you want it back later.

## Known issues

- Not yet tested on hardware; layout and contrast may need tuning after the
  first flash.
- Fallback screens (lock, scan, entry, hotspot, denied TX, large text) keep
  their stock layout, drawn in Mr513 colors.
- Upstream GD support is testing-grade; separate core bugs from Mr513 bugs
  by testing the Default style first.

## Credits

- Upstream firmware: the RadioFoundry project (GPL-3.0/MIT per file).
  All upstream credits and licenses are kept.
- Mr513 display style: original code written for this fork (MIT), carried
  over from the DM-32UV Mr513 and scaled for this screen.

73 — Sean, WRUB513 / WW4EOC
