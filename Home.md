**English** | [Deutsch](Startseite)

# ioBroker.yamaha Wiki

Welcome to the **yamaha** wiki. This adapter controls network-capable Yamaha audio devices — AV receivers, stereo receivers, MusicCast speakers, soundbars and CD receivers — and replaces the two older adapters `yamaha` and `musiccast` with a single one.

## What makes this adapter different

Your device may speak up to **three different protocols**, and the adapter uses **all of them at the same time** on one object tree:

| Protocol | Used by | What it brings |
|---|---|---|
| **YNCA** | network AV receivers from ~2010 to 2020 | the control base: power, volume, inputs, sound programs, zones |
| **MusicCast** | every MusicCast device (~2015 onwards) | media playback, tuner, CD, multiroom, instant push updates |
| **XML** | devices from before ~2010 | the fallback path for the classic generation |

Each datapoint is served by the protocol that reports it best — you do not choose, and you do not need to know which one is active. `info.transports.*` shows you what answered.

## Topics

- **[Setup](Setup)** — finding your device, manual entry, what the instance settings do
- **[Devices](Devices)** — which Yamaha devices work, and what each class can do

More pages follow. The full user documentation also ships with the adapter and is shown in the admin under the instance settings.

## Getting help

Bug reports and feature requests as a [GitHub issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues). Please always include your **adapter version** and the **exact model name** of your device — behaviour differs a lot between generations.
