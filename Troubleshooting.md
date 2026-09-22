**English** | [Deutsch](Fehlersuche)

# When something does not work

Sorted by what you see, not by cause. Each entry names the symptom first.

## "My receiver is not found"

The network search only reaches devices in the **same network segment** as ioBroker, and only devices
that announce themselves at all.

1. **A receiver from before ~2010 never announces itself.** Add it by hand: instance settings → **+**
   → enter the IP address. This is the normal way for that generation, not a workaround.
2. **Several network cards?** Set the **network interface** in the instance settings to the one that
   sits in the same network as the receiver. Without it the search may leave through the wrong card.
3. **Receiver in another subnet or VLAN?** The search does not cross the border. Add it by hand.
4. **Is it reachable at all?** Ping the receiver from the ioBroker host. If that fails, it is a
   network problem, not an adapter problem.

Give every receiver a **fixed address** in your router. The adapter recognises a device by its
identity and follows an address change while it is running — but a device that moves while the
adapter is stopped is only picked up by the next search.

## "Half of my receiver is missing"

The adapter creates **only what the device confirms it can do**. A missing datapoint is almost always
a device that does not have the ability.

1. Look at `<device>.info.transports.*` — see [Protocols](Protocols). A device that only answers over
   one protocol gives you less.
2. Check whether you switched the group off: instance settings → **Data points**. A switched-off
   group is removed from the tree.
3. Zone 2/3/4 only appear if the device answers for them.

Sure your device has the ability?
[Open an issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) with the model
name, the adapter version and the contents of `info.transports.*`.

## "Values only update after a while"

Look at `info.transports.*` again:

- **`ynca` or `yxc` is `true`:** the device reports changes by itself, values should be immediate. If
  they are not, look in the ioBroker log for connection losses.
- **only `xml` is `true`:** this generation has to be polled. The **XML query interval** in the
  instance settings sets how often (default 60 seconds). Lower it if you want faster reaction — but
  the device is being asked every time.

## "The first start takes forever"

That is expected, once. The adapter asks the receiver function by function what it can do, at the
pace the Yamaha specification requires. On a receiver that is roughly half a minute. The result is
remembered per device, so the next start is fast.

It is asked again when the model or the firmware changes, or when an adapter update changes the
questioning itself — the update dialog tells you when that happens.

## "The volume value is not what I expect"

Since 2.8.0 `volume` carries the scale **your receiver itself displays**. On a receiver set to its
number display that is `0 … 97` without a unit; with a decibel display it is something like
`-80.5 … 16.5 dB`. Zones can differ from each other.

If your widget or script expects 0–100, switch on **Volume as 0–100 %** in the edit dialog of that receiver's card.
Then every volume datapoint, in every zone, is a percentage — the adapter converts in both
directions.

Note that a minimum/maximum on an ioBroker datapoint does **not** block a write. It only produces a
warning in the log, and the value still goes to the device. The switch is the actual solution.

## "A zone does not react"

1. Is the zone switched on? `multiroom.zoneN.power`.
2. Does the device answer for that zone at all? If the zone has no datapoints, the device did not
   confirm it.
3. Zone 4 offers power, input, sleep and scene names on any model — nothing else. That is the device.

## "Two adapters are fighting over my receiver"

If you still have the `musiccast` adapter installed next to this one, both talk to the same device.
Delete the `musiccast` instance — see [Upgrade](Upgrade).

## "I deleted a device and it came back" (from the version after 2.11.0)

Deleting is final now. The delete button on a card asks first and tells you what goes with the
device: all of its datapoints, their history and every visualisation binding. A device the network
search found is then on the exclusion list — no search adds it again until you let it back in:

- **+ Add** it by its IP address, or
- open **Excluded devices…** above the device list, tick it, and the next search takes it back.

A device you entered by hand disappears from the list with a restart of the instance — that is the
one write the admin cannot do without.

Up to 2.11.0 the delete could indeed come undone: a device you had entered by hand was not put on
any exclusion list, so the next search found it again. Update, then delete it once more.

## "My receiver got a new IP address" (from the version after 2.11.0)

The adapter knows a receiver by its serial number, not by its address. A found device, and the row
carried over from the previous adapter (its name is an IP address), follow the receiver to the new
address on their own — usually within seconds, because a receiver announces itself on the network
when it comes up, and at the latest by the search a lost connection triggers (about 20 seconds).
The objects stay where they are.

A device you entered by hand stays at the address you typed. When the search sees it answering
somewhere else, the log says so once (`… answers at 192.168.1.20 now, the device table says
192.168.1.10`) — edit the card and enter the new address.

The listener for those announcements uses UDP port 1900, shared with every other UPnP service on
the ioBroker machine. If it cannot use the port, one warning says `SSDP listener unavailable`, and
the adapter falls back to finding address changes through its periodic search only.

Up to 2.11.0 an address change was noticed only after the last protocol gave up (up to 15 minutes
on a MusicCast receiver) plus a five-minute pause, and never for a device from the device table.

## Getting help

[Open an issue](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues) and always
include:

1. the **exact model name** of your device,
2. the **adapter version**,
3. the contents of `<device>.info.transports.*`,
4. the relevant part of the ioBroker log — set the instance log level to `debug` first, reproduce the
   problem, then set it back.
