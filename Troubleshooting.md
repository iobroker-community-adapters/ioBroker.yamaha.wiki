**English** | [Deutsch](Fehlersuche)

# When something does not work

Sorted by what you see, not by cause. Each entry names the symptom first.

## "My receiver is not found"

The network search only reaches devices in the **same network segment** as ioBroker, and only devices
that announce themselves at all.

1. **A receiver from before ~2010 never announces itself.** Add it by hand: instance settings → **+**
   → enter the IP address. This is the normal way for that generation, not a workaround.
2. **Several network cards?** Set the **network interface** in the instance settings to the one that
   sits in the same network as the receiver. The search and every connection to a receiver then use that
   card; without it the search may leave through the wrong one.
3. **Receiver in another subnet or VLAN?** The search does not cross the border. Add it by hand.
4. **Is it reachable at all?** Ping the receiver from the ioBroker host. If that fails, it is a
   network problem, not an adapter problem.

Give a receiver you enter by hand a **fixed address** in your router — the adapter cannot follow a
typed address. A found device is recognised by its serial number and followed when its address changes.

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
- **The log says "MusicCast events are not arriving":** the device changed something and its report
  never reached ioBroker — typically another MusicCast program on the same machine, or ioBroker in a
  container that does not let the reports in. The adapter then asks the device regularly and reads
  every write back, so values arrive late, not wrong. "MusicCast events arrive again" in the log means
  the instant reports are back.
- **only `xml` is `true`:** this generation has to be polled. The **XML query interval** in the
  instance settings sets how often (default 60 seconds). Lower it if you want faster reaction — but
  the device is being asked every time.

## "The first start takes forever"

That is expected, once. The adapter asks the receiver function by function what it can do, at the
pace the Yamaha specification requires. On a receiver that is roughly half a minute. The result is
remembered per device, so the next start is fast.

It is asked again when the model or the firmware changes, or when an adapter update changes the
questioning itself.

## "The volume value is not what I expect"

`volume` carries the scale **your receiver itself displays**: a plain number without a unit on a
receiver that counts in its own steps, decibels on one with a decibel display. The range is the one
that receiver declares, and zones can differ from each other.

If your widget or script expects 0–100, switch on **Volume as 0–100 %** in the edit dialog of that receiver's card.
Then every volume datapoint, in every zone, is a percentage — the adapter converts in both
directions.

Note that a minimum/maximum on an ioBroker datapoint does **not** block a write. It only produces a
warning in the log, and the value still goes to the device. The switch is the actual solution.

## "The log says: device refused …"

The receiver itself rejected exactly that command — a value outside what it accepts, or a function
it does not offer in its current state (standby, another input, another zone). The datapoint shows
the device's own value again. A MusicCast device names its reason, for example `Guarded` for "not
possible in the current state".

## "A zone does not react"

1. Is the zone switched on? `multiroom.zoneN.power`.
2. Does the device answer for that zone at all? If the zone has no datapoints, the device did not
   confirm it.
3. Zone 4 has power, input, sleep, its scenes and a player block — no volume and no mute, on any model. That is the device.

## "Two adapters are fighting over my receiver"

If you still have the `musiccast` adapter installed next to this one, both talk to the same device.
Delete the `musiccast` instance — see [Upgrade](Upgrade).

## "I deleted a device and it came back"

Deleting is final. The delete button on a card asks first and tells you what goes with the
device: all of its datapoints, their history and every visualisation binding. A device the network
search found is then on the exclusion list — no search adds it again until you let it back in:

- **+ Add** it by its IP address, or
- open **Excluded devices…** above the device list, tick it, and the next search takes it back.

A device you entered by hand disappears from the list with a restart of the instance.

## "My receiver got a new IP address"

The adapter knows a receiver by its serial number, not by its address. A found device, and the row
carried over from the previous adapter (its name is an IP address), follow the receiver to the new
address on their own, usually within seconds. The objects stay where they are.

A device you entered by hand stays at the address you typed. When the search sees it answering
somewhere else, the log says so once (`… answers at 192.168.1.20 now, the device table says
192.168.1.10`) — edit the card and enter the new address.

## Getting help

[Open a device report](https://github.com/iobroker-community-adapters/ioBroker.yamaha/issues/new?template=device-support.yml) and attach a
**diagnostics report**: instance settings → tab **Expert** → pick the receiver → **Create diagnostics
report**. The adapter reads the receiver over every protocol it speaks — read only, nothing is changed —
and saves one file with what it can do, what it answers, its datapoints and the adapter's recent log
lines, debug included. Addresses, serial numbers, network, room and input names are replaced by markers before
the file leaves the adapter, also for a receiver that is not connected; the adapter writes nothing to disk and holds the report in memory only until
your browser has it. In the
file, `complete` says whether the read ran to its end, and `failed` lists the questions the receiver did
not answer. The report needs a running instance — the tab says so when it is stopped.

The report also shows what happened **before** it, so it helps for a receiver that is off right now: what each
protocol sent and received over the last minutes, the last commands with the protocol that took them (and why another
one was tried), when the receiver went offline and why each protocol stopped, and who served which datapoint at its
last connection. The adapter keeps this in memory only — it starts empty after an instance restart, so make the report
before restarting.

Then describe what you did and what you expected. Without a report, include the **exact model name**,
the **adapter version**, the contents of `<device>.info.transports.*` and the relevant part of the
ioBroker log — set the instance log level to `debug` first, reproduce the problem, then set it back.
