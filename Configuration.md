# Installation and Configuration of Custom Component
First thing is to download the alexa.py file. This file will be placed in your config directory under a folder named custom_components/media_player. If these folders do not exist you can add them.

Once there you’ll need to update your config to include the following:

```yaml
media_player:
  - platform: alexa
    email: your amazon email
    password: your amazon password
    url: amazon.com
```
Once set, reboot and you should see all your Alexa devices in home assistant.

## Configuring Inclusions or Exclusions

Starting with version 0.9.6 you have the ability to only include or exclude devices.  The configuration file needs the Amazon name and **not** the homeassistant entity_id.  To find the Amazon name, check the Alexa app or get it from the raw json from [here (update to your region url](https://alexa.amazon.com/api/devices-v2/device).
 Specifically, look for the “accountName” attribute in the json response.

```json (abbreviated example)
{"devices":[{"accountName":"Kitchen"},  {"accountName":"Stairs"}]}
```

To exclude devices, you will need to exclude them with the `exclude_devices` key.  Please note it is case sensitive and you will need to use quotations for entries with spaces.

```yaml
media_player:
  - platform: alexa
    email: your amazon email
    password: your amazon password
    url: amazon.com
    exclude_devices:
      - "This Device"
      - "Alan's Alexa Apps"
      - Stairs
      - Garage
```

Alternatively, you can only include specific devices using the `include_devices` key. If you have both `include_devices` and `exclude_devices`, the exclude will only remove devices already included. So in the example below, only "Master Bedroom" will be picked up.

```yaml
media_player:
  - platform: alexa
    email: your amazon email
    password: your amazon password
    url: amazon.com
    include_devices:
      - "Master Bedroom"
      - Stairs
    exclude_devices:
      - Stairs
      - Garage
```
