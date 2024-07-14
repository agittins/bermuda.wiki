## Information Gathering

### Device and Scanner counts

In versions v0.6.8 and after (and `main` from July 12, 2024) Bermuda's configuration dialog will display how many scanners it can see, how many bluetooth devices it can see, and how many of those are "active", meaning they have timestamps less than `10 seconds` old. This can be helpful to know if your bluetooth backend is working properly.

- Go to "Settings", "Devices and Services", "Bermuda"
- Click `CONFIGURE`
- Note the text at the top of the dialog
- You can just close the dialog at that point, you don't need to go through the "Submit" steps.

Screenshot:
![image](https://github.com/user-attachments/assets/d80cfe65-0c18-4e8d-a860-324b0955e490)

> If the device or scanner counts look off, Bermuda will give some hints as to what you can do about it. Generally, it will boil down to checking your HA bluetooth config, [[ESPHome Config|ESPHome-Configurations]] and [[Shelly bluetooth proxy settings|Shelly-Device-configuration]].

### Download Diagnostics
The diagnostics function (added to `main` July 12, 2024, present in versions >= v0.6.8) gives you a json file containing specifics about how your Bermuda installation is configured and also the current internal state of the integration (list of devices, their properties etc). The information is "redacted", meaning that all the MAC addresses are replaced with non-identifying names to guard your privacy. This is intended to make the file safe to post publicly online, but you are still advised to look through the file in case you have device names or other features that disclose information you would rather protect.

Rather than simply replacing the MAC addresses with `xxxx` or similar, Bermuda assigns each address an identifier (like CONF_DEV_3) with which it replaces each occurrence of that MAC. Bermuda also retains the first and last octet of the original MAC, so that it is not enough to uniquely identify it globally, but should give enough of a clue that you can match that identifier with a known device in your config.

- Go to "Settings", "Devices and Services", "Bermuda"
- Click the "meatballs" menu (3 dots arranged vertically) next to the `CONFIGURE` button
- Choose "Download Diagnostics"

Screenshot:
![image](https://github.com/user-attachments/assets/4345ee30-88b3-4b92-83f4-f79bd43e407d)


## Why do my bluetooth devices have only the address and no name?

- You can simply rename your entities if you like.

- You can also tell your bluetooth proxies to send an inquiry in response to
  advertisements, this _might_ cause names to show up. Consider also though
  that it means while your proxy is asking a device for its name it can't be
  listening for BLE traffic to proxy.
  In esphome, this is done by adding `active: true` to the
  `esp32_ble_tracker` section (this is separate from the active property of
  the `bluetooth_proxy` section, which controls outbound client connections).

  The default is `True`, and the templates at Ready-Made Projects also default to
  `True`.

  To be explicit in setting the option, the YAML should contain a section like
  this (there migth be extra paramaters, that's OK):

  ```
  esp32_ble_tracker:
    scan_parameters:
      active: True
  ```

- Also, when you first restart homeassistant after loading the integration it may
  take a minute or so for the system to collect the names of the devices it sees.


## My device switches between Areas every few seconds

- If your device is a "wearable" or otherwise attached to a mammal, the signal strength will tend to vary a lot,
  and receivers in different directions will get differing signals due to the body absorbing signals travelling
  through it (some signal will usually still arrive, but possibly via reflections instead of directly).
  This makes it difficult/impossible to tell which receiver is physically closer to the device on signal strength
  alone. There are a few workarounds you can try:
  - More distance between proxies. If you have two adjacent rooms, avoid putting the proxies on either side of the common
    wall. Instead, move one or both so that they have more separation, giving them a better chance to distinguish the
    signal strength.
  - Add a second (or third!) proxy in the same area. When one proxy is blocked by a body, the other one might get
    a stronger signal. Obviously this is not ideal financially, but it can make a significant difference.
  - Wait for [trilateration](https://github.com/agittins/bermuda/issues/21) (but still keep deploying proxies in
    the meantime!). Trilateration will use the signals from *all* proxies to decide which Area a device is in.
    Hopefully this will mean much higher accuracy, since Bermuda can then make better choices about device locations
    under more challenging signal conditions.

## My device switches between Areas occasionally, despite not moving

Measuring distance using RSSI is inherently noisy, so it's important to have reasonable expectations. However we
typically find that Bermuda can do a reasonable job in most cases, and the simplistic area matching we have currently
(prior to having [trilateration](https://github.com/agittins/bermuda/issues/21) support) should be fairly stable.

That said, it's possible that your proxy is rebooting, crashing or dropping off the network:

- If you are using **esphome** proxies,
  you might have your `window` and `interval` timings set too close to each other, or they might be too long or too
  short.
- If you are using **Shelly** devices, it's possible that you have a non-standard BLE script installed, or perhaps
  multiple BLE scripts installed on the device. Use the latest firmware, and only install the BLE script that comes
  bundled with the HA Shelly integration - it will automatically install it for you when you configure either Passive
  or Active Bluetooth Scanning.