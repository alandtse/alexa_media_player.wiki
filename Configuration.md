# Installation and Configuration 
## (Versions > 1.0.0)
**Please note these are pre-release instructions for a pre-release build with breaking changes. You should only be using this version if you are comfortable debugging issues without help.**

### Update HA to 0.88.0 or above.
The latest build will only work on **HA >= 0.88.0**. We are targeting that release now.

### Install dependencies
As of 1.0.0 we have broken out the alexapy library into a separate library as required by Home assistant. The beta repo is [here](https://gitlab.com/alandtse/alexapy). Currently it is unpublished to pypi but may be installed manually using pip below:
```bash
pip3 install --force git+https://gitlab.com/alandtse/alexapy.git
```
As this is a dev build without version control, if something is breaking, please rerun the install command to force an update if you receive any errors.

### Download python files
Reproduce the directory structure of the [experimental dev branch](https://github.com/alandtse/custom_components/tree/dev) in your config directory custom_components directory and copy alexa_media.py. Currently it should look like:
```
custom_components
  alexa_media
    __init__.py
    const.py
    media_player.py
```

### Configure HA
Once there you’ll need to update your config to include the following under the **alexa_media domain**:

```yaml
alexa_media:
  accounts:
    - email: your amazon email
      password: your amazon password
      url: amazon.com
```

Multiple accounts has been added but [need feedback](https://github.com/keatontaylor/custom_components/issues):
```yaml
alexa_media:
  accounts:
    - email: your amazon email
      password: your amazon password
      url: amazon.com
    - email: your second email
      password: your amazon password
      url: amazon.com
```

Please note that for version 1.0.0 and greater, all other instructions should use the alexa_media domain and not the media_player domain.

## (Versions < 1.0.0)
First thing is to download the media_player alexa.py file. This file will be placed in your config directory under a folder named custom_components/media_player. If these folders do not exist you can add them.

Once there you’ll need to update your config to include the following:

```yaml
media_player:
  - platform: alexa
    email: your amazon email
    password: your amazon password
    url: amazon.com
```
Once set, restart home assistant and you should see all your Alexa devices in home assistant. Amazon may require additional steps like a Captcha or 2FA. In this case, home assistant will provide a configurator to guide you through final installation.

## Configuring Inclusions or Exclusions (versions >= 0.9.6)

Starting with version 0.9.6 you have the ability to only include or exclude devices.  The configuration file needs the Amazon name and **not** the homeassistant entity_id.  To find the Amazon name, check the Alexa app or get it from the raw json from [here (update to your region url](https://alexa.amazon.com/api/devices-v2/device).
 Specifically, look for the “accountName” attribute in the json response.

```json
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
### Last called device (versions >= 0.10.0)
Each device will report an attribute on whether it is the `last_called` device or not. This allows us to identify the device that was called according to the Alexa Activities API. This is updated based on the [scan_interval](#scan-interval-versions--100).

Here is an example to create a sensor based off the attribute.
### Creating sensor.last_alexa
```yaml
sensor:
  - platform: template
    sensors:
      last_alexa:
        value_template: >
          {%- for entity in states.media_player -%}
            {%- if state_attr(entity.entity_id, 'last_called') == True -%}
              {{ entity.entity_id }}
            {%- endif -%}
          {%- endfor -%}
```
### Scan interval (versions >= 1.0.0)
The default scan_interval has been increased from 30 seconds to 60 seconds and is now configurable. There is still a non-user configurable hard limiter at 15 seconds.

**Please be careful as each additional Alexa device on your network will contact Amazon and excessive flooding may result in Amazon throttling your account.**  As of 1.0.0, we have implemented countermeasures so media players will stop polling when idle. Polling will resume automatically if controlled via voice or through HA. 

```yaml
alexa_media:
  accounts:
  - email: your amazon email
    password: your amazon password
    url: amazon.com
    scan_interval: 30
```
