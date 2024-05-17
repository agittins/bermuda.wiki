Shelly devices (Gen2 and later) support acting as bluetooth proxies for HA. This means if you already have Shelly switches etc installed, you can get BLE location tracking essentially for free!

[From John Munro's experience](https://community.home-assistant.io/t/bermuda-bluetooth-ble-room-presence-and-tracking-custom-integration/625780/84?u=agittins) the configuration is pretty simple:
- In HA, `Devices and Services`, `Shelly`:
- On each device, click `CONFIGURE`
- For "Bluetooth scanner mode" choose `Active` and `SUBMIT`
  - You can choose `Passive` instead, but active mode will give you discovered device names more reliably.

![image](https://github.com/agittins/bermuda/assets/752405/9dd990cc-10c9-4d8b-8e47-9f02884e8938)
(Image courtesy of JHM)

This should be all that's required to get your Shelly devices reporting bluetooth advertisements into Home Assistant!

Some caveats:
- My understanding is that the Shelly firmware will only update a given device's advertisement every three seconds, so you might find it slightly less responsive than an esphome device for tracking movement. But it should be just as fast for the initial "arrival" indications.
- Shelly cautions against tightening the interval/window timings, but it seems likely one could experiement - just bear in mind if you lock up your shelly device it might be more difficult to recover if it's already behind plastering and wall-plates!

My advice is to just use the default script installed by the Shelly integration, and once you see *any* adverts showing up, leave it alone and examine the debug info in HA (using the `dump_devices` service in Bermuda is very helpful) to see what things are being reported and at what intervals.