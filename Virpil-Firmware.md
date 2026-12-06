Luscus is aligned with Virpil's firmware **VPC-JOY-20261027**, the one the current VPC Software Suite requires. We strongly recommend it: it is the firmware Luscus is tried on, and this page shows how to set it up so that Luscus gets the most out of your devices.

**Keep the configuration as simple as you can.** Luscus is made to get the most out of the factory configuration — the profile the tool's wizard creates —, with a setting or two at most. What your LEDs show, and when, is decided in Luscus by your layouts: you change it at any time, without touching the firmware.

Tried on this firmware: the MongoosT-50CM3, the Control Panel #1 — alone, behind a MongoosT-50CM3 or behind a WarBRD-D base —, and the WarBRD-D base with an ALPHA Prime grip. The Control Panel #2 and the Control Panel #3 are in beta: drawn from Virpil's documentation, not yet tried on the device. If you own one, tell us how it goes in an [issue](https://github.com/LookForward-IT/luscus/issues).

## Which firmware do you have?

- **In Luscus**, the **System** tab shows the vendor of each device: `VIRPIL Controls 20261027` means you are on the right firmware.
- **In VPC Configuration Tool**, the firmware reads `VPC-JOY-20261027`.

## Update first, then set up Luscus

Update the firmware before you add your devices in Luscus. An update can change what Windows receives from a device — how its inputs are numbered, sometimes its product id —, and Luscus learns your inputs as they are when you assign them.

**Updating later?** Your devices, their controls, your layouts and your profiles stay as they are; only the assignment is done again. If a device shows as absent in the **Devices** tab, choose its connection again under **Connected to**; then choose **Assign inputs…** and let Luscus lead you through its controls.

## Update your devices

1. Install the [VPC Software Suite](https://support.virpil.com/en/support/solutions/articles/47001249267-vpc-software-suite) 20261027 from Virpil.
2. Open **VPC Configuration Tool**. A device on another firmware is listed as not supported: update it as the tool asks.
3. **A panel plugged into the AUX port** of another device has its own firmware: plug it alone into a USB port, update it, then put it back on the AUX port.
4. **Prefer a new profile to an old one.** A profile saved under an older firmware describes the device as that firmware read it: imported under 20261027, it can shift the buttons behind a grip or a panel — some answer wrongly, others not at all. The safe way is a new profile made with the tool's wizard — your base, your grip, the panel on its AUX port —, where you put back your own values: dead zones, encoder delay, extra logical buttons. If you import an old profile all the same, try every button in the tool's tester before going on.
5. **Check the calibration** in the AXIS tab: it is usually kept through the update. If an axis's Value does not move while its Raw Value does, calibrate the axes again.
6. **If you use HidHide**, tick your devices again in its list after the update.

## Settings that help Luscus

Start from the factory profile; these few changes are all Luscus asks.

- **Encoders: the shortest delay your games still read.** The tool's *Encoders delay timer* (factory value 100 ms) is the length of the pulse an encoder sends at each step. A long delay loses steps of a quick turn — at 40 ms already most of them —; a very short one keeps them all for Luscus, but a game or a simulator may miss pulses that brief: with *No Delay*, a flight simulator was seen missing most of them. Lower the delay one value at a time, and check in each of your games that every step of a turn still registers. The setting covers every encoder of the device, scroll wheels included.
- **Leave the LEDs to Luscus.** The firmware can light a LED on a few simple conditions (*Simple LED's indication*): leave them unset, they write over the colours Luscus gives.
- **Keep the factory decoding** of hats and encoders: it turns the contacts of a hat or an encoder into clean directions, and loses nothing.
- **A selector position without its own button** — on a factory MongoosT-50CM3, one position of each switch T1 to T4 sends nothing — needs no change in the firmware: in the guided assignment, tick **No button at this position** for it.
