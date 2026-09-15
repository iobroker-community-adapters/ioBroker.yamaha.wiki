**English** | [Deutsch](Einrichtung)

# Setup

The short version is in the [adapter documentation](https://github.com/iobroker-community-adapters/ioBroker.yamaha/blob/master/docs/en/README.md) shown inside the admin. This page covers what happens underneath — useful when something does not look the way you expect.

## Do I need this page?

Read on if a device was not found, if only part of your receiver shows up, or if you want to understand why the first start takes a while.

## What happens on the first start

1. **Discovery** — the adapter sends a network search (SSDP) and asks every answering device who it is. Devices you entered by hand are started immediately and are never delayed by the search.
2. **All three protocols are tried in parallel** — YNCA, MusicCast and XML. Whatever answers is used; a protocol that stays silent simply does not appear.
3. **The device is asked what it can do.** This is the part that takes time on a receiver: the adapter asks it function by function, at the pace the Yamaha specification requires (10 requests per second). Expect roughly **30 seconds** on a first contact.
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

Give the receiver a **fixed address** in your router. The adapter recognises a device by its identity rather than its address and follows it when the address changes — but only while the adapter is running. A device that moves while the adapter is stopped is only picked up by the next network search.

## Devices entered by hand and found devices, side by side (since 2.9.0)

Both stores run together. Until 2.9.0 the device list **was** the switch: a single entry in it stopped
the network search for the whole instance — every device found before that fell out of the run and its
object tree went with it. The running set is now the union of both, and one setting decides whether the
search runs at all:

| **Search the network for devices** | What happens |
|---|---|
| _Automatically (while the list is empty)_ — the default | searches as long as you have entered nothing; that is what every installation did before 2.9.0, so an update changes nothing by itself |
| _Always_ | searches next to the devices you entered — mixed operation |
| _Never_ | your list alone, no search |

**A device that was found earlier and is not searched for any more keeps its object tree** (since
2.9.1): its datapoints and their history stay, they are simply marked offline, and one log line says
why the device is quiet. Only the delete button on its card removes it for good. Up to 2.9.1 the
whole tree — recordings and VIS bindings included — vanished as soon as the list got its first entry.

**Every card shows a speaker symbol** for the volume: with **Volume as 0–100 %** switched on it is a speaker
with a percent sign and the main zone's current volume under it, otherwise the plain speaker — so you see at a
glance which scale a receiver's volume datapoints carry. Whether a device that drops off is searched for again
depends on where it came from: a found device may have moved, a hand-entered one sits at the address you typed.

**Every card can be edited**, found ones included — name, address, and the percent switch. Two things
are worth knowing:

- Giving a found receiver a **fixed address** in your router and typing it in **moves** the device into
  your list. From then on it counts as entered by hand and the search leaves it alone. That is the
  intended path, and it is why the address of a found device is editable at all.
- **The object id never changes**, whatever you type — what you type becomes the display name. So
  renaming never costs you the datapoints, their history or your VIS bindings.

## The network interface setting

This setting decides which network card the **search** leaves through. It does **not** affect the port MusicCast devices push their updates to. If you have several network cards and the search finds nothing, naming the right one here usually fixes it.

Next to it the settings show the **MusicCast event port** (UDP 41100). It cannot be changed — the protocol fixes it — and it is shown so the Admin warns you when a second instance on the same host would take the port.
