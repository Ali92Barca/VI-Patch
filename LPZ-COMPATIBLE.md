# LPZ-compatible VI-Patch + GTA VI Radio

This branch contains two payloads that are meant to run **together**, plus
LPZ Framegen:

1. **VI-Patch** (repository root) — the main patch payload.
2. **GTA VI Radio** (`gta-vi-radio/`) — a separate payload containing only
   the Custom radio and everything it needs. It does not depend on
   Unlock hidden settings: song names and the station icon work in full
   even if the main payload is absent or hidden settings are off.

Verified together on console: hidden settings shown, Custom radio songs
and song names working, and LPZ Framegen 2.0.0 running at 60 FPS.

## What changed vs upstream

- Upstream PRs **#223** (keep Custom's wheel label in non-English games)
  and **#228** (start the radio player when music is in album folders)
  are applied.
- The Unlock hidden-settings / song-name tables were moved out of the
  read-only padding area (`0x9EC8EC0..0x9ECC000`) into VI-Patch's own
  memory block (`0xE810000..0xE812412`, names table at `0xE810D30`).
  LPZ Framegen 2.0.0 places its blob in that padding area and refuses
  to inject if it is occupied
  (`pad: area ... in use by another patch`), so the tables had to move.
  Both payloads use the same new table location. A side effect: hidden
  settings now apply at the main menu together with the own memory
  block, so wait a few seconds at the main menu before entering the
  game or Settings.
- The Custom radio was split into the separate **GTA VI Radio** payload
  (names cave at `0x8F69580`, icon hook at `0x8F69800`, both below the
  old LPZ cave range). It reuses the main payload's own memory block
  when present, creates its own when running standalone, coordinates
  with Unlock when that is enabled, and restarts the radio player if
  the main payload stopped it.

## Required configuration

In the main payload's config `/data/vi-patch/vipatch.txt`:

```ini
Custom radio=0
No clothing=0
Unlock hidden settings=1
```

**`Custom radio=0` in the main patch is required** — the radio is
provided by the separate GTA VI Radio payload, and running both radios
at once makes them fight over the player. `No clothing=0` is required
because the radio payload uses that cave space.

The radio payload has its own config, created on first run:
`/data/vi-patch/gta-vi-radio.txt` (`Custom radio=1` by default).

## Run order

1. Full power-off (not Rest Mode), then run the exploit as usual.
2. Send the main **VI-Patch** payload first.
3. Send **`gta-vi-radio.elf`** second.
4. Send **LPZ Framegen** third.
5. Start the game and wait a few seconds at the main menu.

## Songs and radio settings

- Songs: `/data/vi-patch/radio/` on the console, or a `radio` folder on
  USB (`/mnt/usb0..7/radio/`). Formats: mp3, flac, wav, ogg. Songs
  directly in `radio/` form the Custom folder; each first-level
  subfolder containing songs becomes its own station/folder.
- Radio settings: `/data/vi-patch/radio/radio.txt`
  (`mode=car|always`, `shuffle=1`, `volume=70`, `autostart`).
- Logs: main payload `/data/vi-patch/payload.log`, radio payload
  `/data/vi-patch/radio.log`, radio player
  `/data/vi-patch/radio/radio.log`, LPZ `/data/lpz/LPZ_LOG.txt`.

## Built files

The prebuilt `.elf` files are **not** in this repository (this branch
was pushed as a text-only snapshot; binaries and images are excluded).
Build them from source (below), or use builds matching these hashes:

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| `vi-patch.elf` (main payload) | 1,114,568 | `12f2ffbc922ce74497de21e86423efc0ba58146f828cd19fc50516a82562c8fd` |
| `gta-vi-radio.elf` (radio payload) | 1,012,008 | `e0a635290cc6105a73ac8f036ad638f1036ef55dde98f5d77cd94ba755f3959a` |

## Building

Requires the PS5 Payload SDK
(<https://github.com/ps5-payload-dev/sdk>). For each payload:

```sh
# main payload (repository root)
cd src
PS5_PAYLOAD_SDK=/path/to/ps5-payload-sdk bash build.sh
# -> src/vi-patch.elf

# radio payload
cd ../gta-vi-radio/src
PS5_PAYLOAD_SDK=/path/to/ps5-payload-sdk bash build.sh
# -> gta-vi-radio/src/vi-patch.elf  (rename to gta-vi-radio.elf)
```

`python3 src/check_caves.py` should report 0 problems for both payloads.
Note that binary/image assets (`.elf`, `.png`, `.jpg`, `.rgba`, `.bin`,
`.o`) are not included in this branch, so a from-scratch build may need
those assets from upstream.
