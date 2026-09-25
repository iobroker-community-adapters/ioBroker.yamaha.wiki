**English** | [Deutsch](Einrichtung)

# Setup

The short version is in the [adapter documentation](https://github.com/iobroker-community-adapters/ioBroker.yamaha/blob/master/docs/en/README.md) shown inside the admin. This page covers what happens underneath — useful when something does not look the way you expect.

## Do I need this page?

Read on if a device was not found, if only part of your receiver shows up, or if you want to understand why the first start takes a while.

## What happens on the first start

1. **Discovery** — the adapter sends a network search (SSDP) and asks every answering device who it is. Devices you entered by hand are started immediately and are never delayed by the search.
2. **All three protocols are tried in parallel** — YNCA, MusicCast and XML. Whatever answers is used; a protocol that stays silent simply does not appear.
3. **The device is asked what it can do.** This is the part that takes time on a receiver: the adapter asks it function by function. Expect roughly **half a minute** on a first contact.
4. **The result is remembered per device.** The next start uses it, so it is fast. The memory is thrown away by itself when the model or the firmware changes — or when an adapter update changes how the questioning works.

## Which protocol is my device using?

Look at `<device>.info.transports.*` — one flag per protocol, `true` if it answered:

| What you see | What it means |
|---|---|
| `ynca: true` only | a network AV receiver, roughly 2010–2020, no MusicCast |
| `ynca: true` + `yxc: true` | a MusicCast AV receiver — the common case from ~2015 |
| `yxc: true` only | a speaker, soundbar or CD receiver |
| `xml: true` only | a receiver from before ~2010 |
| everything `false` | the device did not answer at all — see [Troubleshooting](Troubleshooting) |

You never choose a protocol. Each datapoint is served by whichever one reports it best, and a value written by you is routed to the protocol that can actually set it.

## Devices that cannot be found automatically

A receiver from before about 2010 does not answer a network search and **must** be entered by hand with its IP address. The same applies whenever the device sits in a different network segment than ioBroker, because the search does not cross subnet borders.

Give a receiver you enter by hand a **fixed address** in your router — the adapter cannot follow a typed address. A found device is recognised by its serial number and followed when its address changes.

## Devices entered by hand and found devices, side by side

Both run together: the running set is the union of your list and the devices the search found, and one
setting decides whether the search runs at all:

| **Search the network for devices** | What happens |
|---|---|
| _Automatically (while the list is empty)_ — the default | searches as long as you have entered nothing; a list holding only the row carried over from the old adapter counts as empty |
| _Always_ | searches next to the devices you entered — mixed operation |
| _Never_ | your list alone, no search |

**A device that was found earlier and is not searched for any more keeps its object tree**: its
datapoints and their history stay, they are simply marked offline, and one log line says why the
device is quiet. Only the delete button on its card removes it for good — see
[Troubleshooting](Troubleshooting) for what deleting does and how to admit a device again.

## The device cards

**Every card shows a speaker symbol** for the volume: with **Volume as 0–100 %** switched on it is a speaker
with a percent sign and the main zone's current volume under it, otherwise the plain speaker — so you see at a
glance which scale a receiver's volume datapoints carry.

**Every card can be edited**, found ones included — name, address, and the percent switch. Two things
are worth knowing:

- Giving a found receiver a **fixed address** in your router and typing it in **moves** the device into
  your list. From then on it counts as entered by hand and the search leaves it alone. That is the
  intended path, and it is why the address of a found device is editable at all.
- **The object id is the device's model and the end of its serial number** (`rx-v6a-1a2b`), and it
  never changes, whatever you type — what you type becomes the display name. So renaming never costs
  you the datapoints, their history or your VIS bindings. Two devices of the same model get two ids;
  a device that reports no serial number is known by its model (`rx-v473`, `rx-v473-2`).

## The network interface setting

This setting decides which network card the **search** leaves through. If you have several network cards and the search finds nothing, naming the right one here usually fixes it. The MusicCast event port shown next to it is fixed by the protocol and cannot be changed.
