**English** | [Deutsch](Datenpunkte)

# Datapoints

## Do I need this page?

Read on if you are looking for a specific datapoint, if you are moving scripts from an older version,
or if you want to know what a folder is for.

## How the tree is built

Every receiver becomes **one device node**. Below it sit themed folders. A fully equipped AV receiver
with three zones ends up at roughly 230 datapoints — a soundbar at a fraction of that, because the
adapter creates **only what the device confirms it can do**.

```
yamaha.0.<your receiver>
├── power · volume · mute · input · soundProgram · sleep      ← the amplifier core
├── info.*          model, firmware, IP, connection, protocols
├── player.*        what is playing, transport, browsing, sources
├── tuner.*         band, frequency, presets, RDS, DAB
├── sound.*         tone, surround, equalizer, signal info
├── multiroom.*     zones 2/3/4, party mode, MusicCast groups
├── scene.*         scene recall and the scene list
├── hdmi.*          HDMI outputs, lip sync
├── remote.*        the on-screen remote (cursor, menu)
└── advanced.*      setup-level: maximum volume, input names, speakers
```

Zones repeat the same shape: `multiroom.zone2.volume`, `multiroom.zone2.player.artist` and so on.
What is device-wide (party mode, master power, the MusicCast group) sits directly in `multiroom`.

## The amplifier core — always there

Six datapoints, directly under the device node. These exist on every device and are the ones you will
use in 90 % of all scripts.

| Datapoint | What it does |
|---|---|
| `power` | on / off |
| `volume` | how loud, **in the scale your receiver itself shows** — see the box below |
| `mute` | muted yes/no |
| `input` | the source; the dropdown carries the names **you** gave the sockets on the device |
| `soundProgram` | the sound program / DSP mode |
| `sleep` | sleep timer in minutes |

> **About `volume`:** the datapoint carries what the receiver displays — decibels on a receiver with
> a decibel display, its own number scale otherwise, and the range is what that receiver accepts.
> Zones can differ from each other, because the receiver declares them per zone. If you would rather
> have 0–100 % (most VIS widgets expect that), switch on **Volume as 0–100 %** — in the add/edit
> dialog of that receiver's card, where its name and address are; the card then shows a speaker with a
> percent sign and the current volume as "42 %", so you can see it without opening anything. Then every volume datapoint of it,
> in every zone, is a percentage. The switch belongs to the device: one receiver in percent says
> nothing about the others. (Up to 2.8.0 it was a single instance setting that hit all of them; an
> upgrade keeps whatever each receiver had.)

## `info` — what the adapter knows about the device

`info.model`, `info.firmware`, `info.ip`, `info.connection` (is the device reachable) and
`info.transports.ynca` / `.yxc` / `.xml` — which protocols answered. See [Protocols](Protocols).

## `player` — what is playing

**One block per zone**, and it always describes whatever that zone is listening to — no matter
whether that is the tuner, Spotify, a server or the CD drive. You do not have to look in a different
place per source.

- **Now playing:** `player.artist`, `player.album`, `player.track`, `player.albumArt`,
  `player.source`
- **Transport:** `player.playback` (play/pause/stop), `player.next`, `player.previous`,
  `player.repeat`, `player.shuffle`
- **Times:** `player.elapsedTime` and `player.totalTime` as **numbers in seconds** (for widgets),
  `player.elapsedTimeText` and `player.totalTimeText` as readable text (`1:23`)
- **Browsing:** `player.browse.*` mirrors the device's media menu — eight visible lines,
  `selectLine` acts like OK on the remote, `path` walks a whole path like
  `Bookmarks>Radio Paradise` in one write
- **Per source:** `player.netPlayer.*` (favourites, recent, playlists), `player.cd.*` (the drive),
  `player.bluetooth.*` (pairing), `player.airplay.*`

## `tuner` — radio

One band, one frequency, one preset for AM, FM and DAB: `tuner.band`, `tuner.frequency` (always in
kHz), `tuner.preset`, plus `tuner.presetUp` / `presetDown` / `presetSave` and `tuner.presets` as a
JSON list. RDS texts sit in `tuner.rdsService` / `rdsText` / `rdsProgramType`. Genuinely DAB-specific
detail (service, ensemble, DLS, quality, scan) is under `tuner.dab.*`.

## `sound` — tone and processing

Tone controls (`sound.bass`, `sound.treble`, `sound.subwooferTrim`, `sound.balance`), the equalizer
under `sound.equalizer.*`, processing switches (`sound.direct`, `sound.pureDirect`, `sound.enhancer`,
`sound.extraBass`, `sound.adaptiveDrc`, `sound.clearVoice`, `sound.surroundDecoder`) and — on
MusicCast devices — the current audio signal under `sound.signal.*` (format, bitrate, sample rate).

## `multiroom` — zones and groups

- **Zones:** `multiroom.zone2` … `zone4`, each with its own power, volume, input and player block.
  Zone 4 is deliberately thin — power, input, sleep and scene names is all any model offers there.
- **All zones at once:** `multiroom.masterPower`, `multiroom.party`, `multiroom.partyVolumeUp` /
  `Down`
- **MusicCast group:** `multiroom.group.*` — role (server/client), name, linked devices,
  `linkDevice` and `leave` to build and break groups

## The smaller folders

| Folder | What is in it |
|---|---|
| `scene` | `scene.recall` (writable by number or title) and `scene.list` as JSON with every slot |
| `hdmi` | the HDMI outputs and standby-through |
| `remote` | `remote.cursor` and `remote.menu` — the on-screen remote: up, down, left, right, select, return, home |
| `advanced` | setup-level values: `advanced.maxVolume`, `advanced.inputNames.*`, speaker settings, auto power standby |

## Switching whole groups off

The instance settings have a **Data points** section: Playback & browsing, Tuner, Multiroom, HDMI,
Scenes, Sound, Advanced, Clock & alarm. A group you switch off is removed from the tree and not even
queried, which also speeds up the start. The amplifier core always stays.

## A datapoint you expected is missing?

Almost always the device does not have the ability — see [Devices](Devices) and
[Protocols](Protocols). If your device clearly has it, please open an
[issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) with the model name,
the adapter version and the contents of `info.transports.*`.
