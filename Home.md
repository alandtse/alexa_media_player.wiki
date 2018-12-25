Welcome to the alexa media player wiki!

# What This Is:
This topic and this post is a place I hope to use to collaborate with enthusiastic Home Assistant users that want to see this component become the best it possibly can be. What I hope for is that we can each test and debug features within our skill set to make sure that once submitted for code review to be integrated into an official home assistant component that it will be a seamless experience for all users that wish to enable it.

For anyone who wishes to install the custom component and hassio add-on (or docker container) be aware that this component is absolutely still a work in progress and may have currently unforeseen issues. With that said

# What It Does:
Allows for control of Amazon Echo products as home assistant media devices with the following features:

* Play/Pause/Stop
* Next/Previous (Track)
* Volume
* Retrieval for displaying in home assistant of:
  * Song Title
  * Artists Name
  * Album Name
  * Album Image

# Installation of Custom Component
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

# Notable Additional Features
## Text-to-Speech
Can be invoked from the HA UI services menu. media_player.alexa_tts and requires a payload like this:

```json
{"entity_id": "media_player.bedroom_echo_dot", "message": "Test message"}
```

**The Media_Player UI will not work!**

### Known working languages:
* US English
* [Italian](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/1334)
* [Mexican Spanish](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/1431)

## Online status of devices 
Additional attribute to tell you if the Alexa device is online (extremely useful if you want to send a TTS after one has come back online (such as one in a vehicle)

# FAQ and common errors
> idna.core.InvalidCodepoint: Codepoint U+201C at position 1 of '“amazon' not allowed

You copy and pasted the configuration values with a "smart" quotation which is unsupported.  Remove or change the quotations in the configuration.

> TTS doesn't support my language. (e.g., Spanish).

Amazon may not have enabled this. Please review [this list](#known-working-languages) for known supported languages.  Does your mobile app work with the language? If not, it's probably Amazon. 

> Sorry, text to speech cannot be read with the alexa tts media player service

Don't use the media player UI. You need to use media_player.alexa_tts. If you can code, you can also fix the Media player UI.

> Alexa suddenly stopped working. It was working for a few months.

The login cookie may have expired.  Delete your alexa_media.pickle from your configuration directory and restart HA. If you're uncomfortable deleting it, rename it to alexa_media.pickle.old so you can restore it.

> urllib3.exceptions.NewConnectionError: <urllib3.connection.VerifiedHTTPSConnection object at 0x7010b490>: Failed to establish a new connection: [Errno -3] Try again
> urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='alexa.amazon.com', port=443): Max retries exceeded with url: /api/devices-v2/device (Caused by NewConnectionError('<urllib3.connection.VerifiedHTTPSConnection object at 0x7010b490>: Failed to establish a new connection: [Errno -3] Try again',))
> requests.exceptions.ConnectionError: HTTPSConnectionPool(host='alexa.amazon.com', port=443): Max retries exceeded with url: /api/devices-v2/device (Caused by NewConnectionError('<urllib3.connection.VerifiedHTTPSConnection object at 0x7010b490>: Failed to establish a new connection: [Errno -3] Try again',))

Reboot. Connection pool issues are deeper issues for HA.

> How do I enable debug logging for the component?

To turn on DEBUG mode, you’d need to edit your configuration.yaml:
```yaml
logger:
  logs:
    custom_components.media_player.alexa: debug
```
> My question or issue isn't here!

Search the [community thread](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/) and put the answer here or file an [issue](https://github.com/keatontaylor/custom_components/issues) if it's new.