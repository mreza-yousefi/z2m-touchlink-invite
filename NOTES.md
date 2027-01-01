# Touchlink invite for Zigbee2MQTT

Adds a Touchlink action that invites one device found by a scan into the current Zigbee network. It works the same way IKEA remotes add routers. Once the device has joined, it is interviewed as usual.

Motivation: the IKEA DUBBELKISEL LED driver (E2512) is Matter over Thread, but it also speaks Zigbee to IKEA remotes. Touchlink scan, identify and factory reset all work on it. Even so, no button sequence, power-cycle sequence or permit join gets it to join a Zigbee network.

**Status:** tested on real hardware on 28 Dec 2026. An IKEA DUBBELKISEL (`DUBBELKISEL 15W EU`, firmware 1.1.5) joined a Z-Stack network (Zigbee2MQTT 2.14.3, zigbee-herdsman 11.2.0, coordinator firmware 20240710). It works as a router with on/off and brightness, also after being unplugged and moved.

- The scan response had key bitmask `0x10`, so the master key (index 4) was used. The device accepted the join request and announced itself within the same second.
- The first interview failed because it started while the coordinator was still in InterPAN mode. A second interview worked. The code now waits until the channel is restored. That last fix is unit tested, but not repeated on hardware.

## Usage

1. Bring the device close to the coordinator (within a few cm to 1 m).
2. Scan: `zigbee2mqtt/bridge/request/touchlink/scan`. Note the `ieee_address` and `channel` of the device in the response.
3. Invite:
   ```
   topic:   zigbee2mqtt/bridge/request/touchlink/invite
   payload: {"ieee_address": "0x...", "channel": 11}
   ```
   Response: `{"data": {"ieee_address": "0x...", "channel": 11}, "status": "ok"}`. On failure: `{"data": {}, "status": "error", "error": "<reason>"}`.
4. Within a few seconds the device should announce itself, and Z2M interviews it. Permit join is not needed, because the device rejoins with the network key it was given.

## How it works (zigbee-herdsman `Touchlink.invite(ieeeAddr, channel)`)

1. Switches the InterPAN channel to the device's channel and sends a scan request. It tries up to 5 times and collects all responses, so another lamp answering first doesn't matter.
2. Reads `responseID`, `keyBitmask` and the factory-new flag from the scan response.
3. Picks a key index. Master (4) is preferred, then certification (15), then development (0).
4. Encrypts the network key as the ZLL spec describes:
   - Master or certification key: `transportKey = AES-ECB(K, tid‖tid‖rid‖rid)`.
   - Development key: `"PhLi"‖tid‖"CLSN"‖rid`.
   - In both cases: `encKey = AES-ECB(transportKey, networkKey)`.
   - Byte order follows Z3sec (IDs as big-endian u32), which has been shown to work against Hue and IKEA.
5. Sends a `networkJoinRouter` request (0x12) with the same transaction ID. It carries:
   - the network's PAN ID, extended PAN ID, channel and update ID
   - a random network address that no known device uses
   - zeroed group and address ranges
6. Waits up to 3s for the join response:
   - Status ≠ 0 means an error.
   - No response only logs a warning, because the real proof is the device announce.
7. Always restores the InterPAN channel.
8. Registers the device. Z-Stack sends no "device joined" message here, only a device announce, which the controller normally ignores for unknown devices. The invited device is let through, but only after the channel is restored. If the announce was missed, `invite` asks the assigned address for its IEEE address (up to 5 times, 2s apart).
9. Fails with a clear error if the device never shows up, and releases the Touchlink lock.

## Changes

| Repo | Files |
|---|---|
| zigbee-herdsman | `src/controller/touchlink.ts`: `invite()` and pure crypto helpers. `src/controller/controller.ts`: passes the network info to Touchlink and forwards Touchlink cluster payloads to it. `test/controller.test.ts`: new tests for the invite, the announce and the crypto helpers. |
| zigbee2mqtt | `lib/extension/bridge.ts`, `lib/zigbee.ts`, `lib/types/api.ts`: the `touchlink/invite` request. Tests in `test/extensions/bridge.test.ts`. |

Patches: `zigbee-herdsman-touchlink-invite.patch` and `zigbee2mqtt-touchlink-invite.patch`. Made against zigbee-herdsman `a9a1006` and zigbee2mqtt `11eb3b1`; pull request for zigbee-herdsman: https://github.com/Koenkk/zigbee-herdsman/pull/2026. Each patch is under the license of its project (zigbee-herdsman: MIT, zigbee2mqtt: GPL-3.0). Zigbee2MQTT has to be run with the patched zigbee-herdsman.

**Testing:**
- **Z2M:** all tests pass, with 100% coverage.
- **Herdsman:** all tests pass, with 100% coverage. Build and lint are clean. (An earlier version of this patch left timers running in its own tests, which made one other controller test fail. Fixed.)

**Not done:**
- **Frontend:** no Invite button in the Touchlink page (separate windfront repo).
- **Docs:** no page on zigbee2mqtt.io.

## Hardware test: what to look for

- Run Z2M with a debug log level.
- Look for the line `Inviting '<ieee>' with key index 'N' and network address 'N' (factory new: true)`, then the outgoing touchlink ZCL frames.
- Success: the device announce, then the interview.
- Warning `No response to Touchlink join request`: not a failure by itself. Wait for the announce.
- Device doesn't join: most likely the network key byte order in the transport key, which would mean the device decrypts a different key. Next most likely is the key index choice.

## Risks and open points

- **No published test vector:** the crypto vectors in the tests come from openssl using Z3sec's convention. The master key path (index 4) is proven by the real join; the certification and development keys are not.
- **Network key source:** the key comes from the `network_key` setting. If the coordinator is running a network restored with a different key, the device gets the wrong one.
- **Update ID:** Z-Stack always reports `nwkUpdateID = 0`, and that value is passed through.
- **Factory new:** `invite` doesn't require the target to be factory new. It only logs the flag.
- **Proximity:** the scan response's RSSI correction isn't used, so there is no proximity check.
