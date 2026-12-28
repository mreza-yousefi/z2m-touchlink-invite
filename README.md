# IKEA DUBBELKISEL LED driver (E2512) in Zigbee2MQTT, without an IKEA hub or Thread

The driver is sold as Matter over Thread, but it also speaks Zigbee to IKEA remotes. None of these got it into Zigbee2MQTT: a 10 s reset, 4x or 8x button presses, 12 power cycles with pairing open, or a Touchlink reset (it goes back to Matter mode).

What worked: sending it the same Touchlink "join router" request that IKEA remotes send. Zigbee2MQTT doesn't have that yet, so these patches add it as `bridge/request/touchlink/invite`.

Tested with one driver (firmware 1.1.5), Zigbee2MQTT 2.14.3, zigbee-herdsman 11.2.0 and a Z-Stack coordinator. It joined at once, works as a router with on/off and brightness, and reconnected after being moved. The effects (breathe, blink) do nothing visible on the LEDs.

Notes: the network key is sent encrypted with a publicly known Touchlink key, so do this only where you trust the surroundings. The first interview failed on a timing bug; the fix is included but only unit tested. Code and text were written with AI assistance. No warranty.

Usage and technical details: [NOTES.md](NOTES.md)
