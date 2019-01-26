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

## Experimental Feature
### Last called device
Each device will report whether it is the `last_called` or not. This could allow us to identify the device that was called according to the Alexa Activities API.

### Creating sensor.last_alexa
```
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