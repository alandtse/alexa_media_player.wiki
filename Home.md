Welcome to the alexa media player wiki! Please help us update this if you see errors or things to add.
- [What This Is](#what-this-is)
- [What It Does](#what-it-does)
- [Notable Additional Features](#notable-additional-features)
  * [Run Custom Command](#run-custom-command)
  * [Play Music](#play-music)
    + [Examples](#examples)
      - [Spotify](#spotify)
      - [Amazon](#amazon)
      - [Apple Music](#apple-music)
      - [Deezer](#deezer)
      - [I Heart Radio](#i-heart-radio)
      - [Tunein](#tunein)
      - [SAAVN (JIOSAAVN)](#saavn--jiosaavn-)
      - [SiriusXM](#siriusxm)
    + [Play in Alexa groups](#play-in-alexa-groups)
    + [Shuffle Play](#shuffle-play)
    + [Timer](#timer)
    + [Query errors](#query-errors)
  * [Play sounds](#play-sounds)
    + [Examples](#examples-1)
    + [Known available sounds:](#known-available-sounds)
  * [Set Echo Show background](#set-echo-show-background)
    + [Examples](#examples-2)
  * [Notification service](#notification-service)
  * [Online status of devices](#online-status-of-devices)
  * [Last called device](#last-called-device)
    + [Creating sensor.last_alexa](#creating-sensorlast-alexa)
    + [Setting the volume for the last called device at a certain level](#setting-the-volume-for-the-last-called-device-at-a-certain-level)
    + [Send a tts to the last called alexa device:](#send-a-tts-to-the-last-called-alexa-device-)
    + [update_last_called service](#update-last-called-service)
  * [Sequence commands](#sequence-commands)
  * [Automation routines](#automation-routines)
  * [Triggering a skill](#triggering-a-skill)
    + [Common Skill IDs](#common-skill-ids)
  * [Automatic updates](#automatic-updates)
    + [HACS - Home Assistant Community Store](#hacs---home-assistant-community-store)
  * [Guard Mode](#guard-mode)
  * [Switches](#switches)
  * [Notifications](#notifications)
  * [clear_history service](#clear-history-service)
    + [Delete from certain accounts](#delete-from-certain-accounts)
    + [Delete fewer entries than 50](#delete-fewer-entries-than-50)
    + [Automation example](#automation-example)
  * [Alexa Timers as Sensors](#alexa-timers)
  * [Fire TV (Cube): Controlling external Speakers](#fire-tv-cube-controlling-external-speakers)
  * [Uninstalling Integration](#uninstalling-integration)
  * [In development](#in-development)
    + [Discover and control devices connected to an Echo](#discover-and-control-devices-connected-to-an-echo)
      - [Setup](#setup)
      - [Limitations](#limitations)
- [Guides](#guides)
  * [In German](#in-german)
  * [In English](#in-english)

# What This Is

This is a custom component to allow control of Amazon Alexa devices in Homeassistant using the unofficial Alexa API.

**Please note this mimics the Alexa app so Amazon may cut off access at anytime.**

# What It Does

Allows for control of Amazon Echo products as Home Assistant media devices with the following features:
- Run Custom command
- Play/Pause/Stop
- Next/Previous (Track)
- Volume
- Retrieval for displaying in home assistant of:
  - Song Title
  - Artists Name
  - Album Name
  - Album Image
- Shuffle
- Repeat

# Notable Additional Features
## Run Custom Command
(versions >= 3.4.0)

You can now issue a voice command directly to a device as if you're speaking to it.

```yaml
service: media_player.play_media
target:
  entity_id: media_player.guest_room
data:
  media_content_type: custom
  media_content_id: 'what time is it'
```


## Play Music

We can basically do anything a Alexa [Routine](https://www.amazon.com/gp/help/customer/display.html?nodeId=G202200080) can do. You'll have to [discover specifics](../wiki/Developers%3A-Sequence-Discovery), but here are some examples (and please help add them below!).
To play music using the `media_player.play_media` service, you have to define the media_content_type appropriately. Search the [forum](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/2055) for other examples.

### Examples

<details>
<summary>Service examples</summary>

#### Spotify

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "Release Radar",
  "media_content_type": "SPOTIFY"
}
```

#### Amazon

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "cats the musical",
  "media_content_type": "AMAZON_MUSIC"
}
```

Playlist named "Duets"

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "My playlist Duets",
  "media_content_type": "AMAZON_MUSIC"
}
```

#### Apple Music

```
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "7 rings",
  "media_content_type": "APPLE_MUSIC"
}
```

#### Deezer

```
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "Falco",
  "media_content_type": "DEEZER"
}
```

#### I Heart Radio

```yaml
entity_id: media_player.great_room
media_content_id: kiss
media_content_type: I_HEART_RADIO
```

#### Tunein

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "BBC one",
  "media_content_type": "TUNEIN"
}

_Please note the BBC services are not available via TuneIn in the United Kingdom_
_Try using a custom command instead :)_
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "radio paradise main mix",
  "media_content_type": "TUNEIN"
}

```

#### SAAVN (JIOSAAVN)

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "Madras Melodies",
  "media_content_type": "SAAVN"
}
```

#### SiriusXM

```
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "Big 40 Countdown",
  "media_content_type": "SIRIUSXM"
}
```

</details>

### Play in Alexa groups

It is currently not possible to play to an Alexa group using routines. However, there is currently a hack that may or may not work where you can play to an Alexa group using any Alexa entity on that account. For example, to play "boyz ii men" to the "everywhere group", you can set the "media_content_id" like the following. **NOTE: The "entity_id" is set to `media_player.guest_room`(this could be any alexa device) instead of `media_player.everywhere`**

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "boyz ii men in everywhere group",
  "media_content_type": "AMAZON_MUSIC"
}
```

### Shuffle Play

You can [shuffle](https://github.com/custom-components/alexa_media_player/issues/667), if supported, by mentioning shuffle at the beginning of the `media_content_id`.

Please note that **Amazon seems to have removed** shuffle command as stated in the following [issue](https://github.com/custom-components/alexa_media_player/issues/1327)
We leave the reference here as noone knows if Amazon will ever enable it again...
A possible workaround would be to play the media, enable the shuffle entity then use the media_player.media_next_track service adding some wait in the middle.

```yaml
entity_id: media_player.echo_show
media_content_id: shuffle greenday
media_content_type: AMAZON_MUSIC
```

### Timer

(versions >= 3.2.0)

You can specify the amount of seconds the music will play before stopping. **NOTE: This will only work if the target device is the playing device. If your target device will play on another device, the timer will not work.**

```yaml
entity_id: media_player.echo_show
media_content_id: taylor swift
media_content_type: AMAZON_MUSIC
extra: {"timer": 30}
```

### Query errors

If you get errors, please check Alexa history to see if there's special parsing happening. There have been multiple reports of inconsistent behavior.

**Acronym issues**

[ESPN](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/2086)

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "e._s._p._n. radio",
  "media_content_type": "TUNEIN"
}
```

[NPR](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/2092)

> 1. “BBC one” This works.
> 2. "NPR” This has always worked but no longer…Alexa says it “can not play by artist on Tune-in”
> 3. "N P R” sorta works but picks the incorrect media channel.
> 4. “n. p. r.” now works properly. I found out by verbally asking Alexa to play N P R and checking history.

Please also note that **different** services may parse text differently.

- [Umlaut problems](https://github.com/keatontaylor/custom_components/issues/74#issuecomment-462731989)

## Play sounds 

(versions >= 2.4.0)

Sounds are also available using the `media_player.play_media` service.

### Examples

```json
{
  "entity_id": "media_player.guest_room",
  "media_content_id": "amzn_sfx_doorbell_chime_01",
  "media_content_type": "sound"
}
```

Script sample:

```yaml
###scripts.yaml
door_bell_alexa:
  sequence:
    - service: media_player.play_media
      target:
        entity_id: media_player.guest_room
      data:
        media_content_type: sound
        media_content_id: amzn_sfx_doorbell_chime_01
```

Additional potential sounds can be found [here.](https://developer.amazon.com/en-US/docs/alexa/custom-skills/ask-soundlibrary.html)

### Known available sounds:

<details>
<summary>Click to expand</summary>

Bells and Buzzer

- bells: “bell_02”
- buzzer: “buzzers_pistols_01”
- church_bell: “amzn_sfx_church_bell_1x_02”
- doorbell1: “amzn_sfx_doorbell_01”
- doorbell2: “amzn_sfx_doorbell_chime_01”
- doorbell3: “amzn_sfx_doorbell_chime_02”

Holidays

- xmas_bells: “christmas_05”
- halloween_door: “horror_10”

Misc

- air_horn: “air_horn_03”
- boing1: “boing_01”
- boing2: “boing_03”
- camera: “camera_01”
- squeaky_door: “squeaky_12”
- ticking_clock: “clock_01”
- trumpet: “amzn_sfx_trumpet_bugle_04”

Animals

- cat_meow: “amzn_sfx_cat_meow_1x_01”
- dog_bark: “amzn_sfx_dog_med_bark_1x_02”
- lion_roar: “amzn_sfx_lion_roar_02”
- rooster: “amzn_sfx_rooster_crow_01”
- wolf_howl: “amzn_sfx_wolf_howl_02”

Scifi

- aircraft: “futuristic_10”
- engines: “amzn_sfx_scifi_engines_on_02”
- red_alert: “amzn_sfx_scifi_alarm_04”
- shields: “amzn_sfx_scifi_sheilds_up_01”
- sirens: “amzn_sfx_scifi_alarm_01”
- zap: “zap_01”

Crowds

- applause: “amzn_sfx_crowd_applause_01”
- cheer: “amzn_sfx_large_crowd_cheer_01”

</details>

## Set Echo Show background 

(versions >= 2.10.0)

You can set the background of an Echo Show using the `media_player.play_media` service with `media_content_type` set to `image`. The url must be a valid https image to be accepted. To undo, follow these [instructions](https://www.amazon.com/gp/help/customer/display.html?nodeId=GEGMQEVETYTEQK3S).

### Examples

```yaml
entity_id: media_player.echo_show
media_content_id: "https://home-assistant.io/images/cast/splash.png"
media_content_type: image
```

## Notification service 

(versions >= 1.2.0)

Please see [Notification Component](https://github.com/custom-components/alexa_media_player/wiki/Configuration%3A-Notification-Component) for TTS, announcements, or mobile push.

**Please note we do not support the Media Player UI for TTS!**

## Online status of devices

Additional attribute to tell you if the Alexa device is online (extremely useful if you want to send a TTS after one has come back online (such as one in a vehicle)

## Last called device 

**As of >= 3.6.0, a notify target will be created automatically `notify.alexa_media_last_called`.**

Each device will report whether it is the `last_called` for a specific Alexa account with the attribute `last_called`, the timestamp `last_called_timestamp`, and command `last_called_summary` (summary in versions >= 3.5.0). This allows us to identify the device that was called according to the Alexa Activities API.

For basic TTS notifications you do not need to create your own sensor, but it can be useful for other purposes like [room-aware lighting](https://github.com/custom-components/alexa_media_player/wiki/Examples:-Automations#room-aware-scripts-using-areas) or [sensor reports](https://github.com/custom-components/alexa_media_player/wiki/Examples:-Automations#room-aware-live-sensor-reports).

### Send a TTS to the last called Alexa device:

```yaml
###scripts.yaml

alexa_tts:
  sequence:
    - service: notify.alexa_media_last_called
      data:
        message: "YOUR MESSAGE"
        data:
          type: "tts"
```

### Setting Up a Last Alexa Sensor

Add the following Template sensor configuration to `configuration.yaml` or `templates.yaml` to create the sensor.

```yaml
template:
  - sensor:
      - name: Last Alexa
        state: |-
          {{ expand(integration_entities('alexa_media') | select('search', 'media_player'))
          | selectattr('attributes.last_called', 'eq', True) | map(attribute='entity_id') | first }}
        availability: |-
          {{ expand(integration_entities('alexa_media') | select('search', 'media_player'))
          | selectattr('attributes.last_called','eq',True) | first is defined }}
```

<details>
<summary> Group-Based and Multi-Account Methods </summary>

First, create a group of your Alexa devices.

```yaml
###configuration.yaml
group:
  echos:
    name: All Echos
    entities:
      - media_player.this_echo
      - media_player.that_echo
      - media_player.his_echo_show
      - media_player.her_echo_show
```

Then, use a [template sensor](https://www.home-assistant.io/integrations/template#state-based-template-sensors) to evaluate the group. You have two options when creating your template sensor. The first will work for most users:

```yaml
###configuration.yaml

template:
  - sensor:
      - name: last_alexa
        state: >
          {{ expand('group.echos') | selectattr('attributes.last_called','eq',True) | map(attribute='entity_id') | first }}
        availability: >
          {{ expand('group.echos') | selectattr('attributes.last_called','eq',True) | first is defined }}
```

If you are using more than one Amazon account use the following template sensor to evaluate the group based on timestamp data:

```yaml
###configuration.yaml

template:
  - sensor:
      - name: last alexa
        state: >
          {{ expand('group.echos') | selectattr('attributes.last_called_timestamp') | map(attribute='entity_id') | first }}
        availability: >
          {{ expand('group.echos') | selectattr('attributes.last_called','eq',True) | first is defined }}
```
</details>

<details>
<summary>Script Examples</summary>

#### Using a script to set the volume for the last called device

This can be useful if you want to set up different default volume levels for different echos. For example the Echo dot 2nd gen. is much quieter at volume 0.3 than an Echo dot 3rd gen. So you probably want to set a higher volume for the 2nd gen. Echo dot.


```yaml
###scripts.yaml

alexa_set_volume:
  sequence:
    - service: media_player.volume_set
      target:
        entity_id: "{{ states('sensor.last_alexa') }}"
      data:
        volume_level: >
          {% if is_state("sensor.last_alexa", "media_player.echo_dot_second_gen") %}
            0.5
          {% else %}
            0.3
          {% endif %}
```

[Further Script and Automation Examples](https://github.com/custom-components/alexa_media_player/wiki/Examples:-Automation#guides)

</details>

### update_last_called service 

(versions >= 1.1.0)

You can now force a last_called update with the `alexa_media.update_last_called` service . This is intended to be used in scripts/automations to get the latest data.
With no service data, it will refresh all accounts. If you want to selectively refresh an email account:

```json
{
  "email": ["email1", "email2"]
}
```

## Sequence commands 

(versions >= 1.0.0)

Alexa accepts certain pre-defined sequences and this is what provides TTS and play_media. This is now exposed through the `media_player.play_media` service when the `media_content_type` is set to `sequence`

Example json:

```json
{
  "entity_id": "media_player.alexa",
  "media_content_id": "Alexa.Joke.Play",
  "media_content_type": "sequence"
}
```

Supported sequences (may be region specific):

- Alexa.Weather.Play
- Alexa.Traffic.Play
- Alexa.FlashBriefing.Play
- Alexa.GoodMorning.Play
- Alexa.GoodNight.Play
- Alexa.SingASong.Play
- Alexa.TellStory.Play
- Alexa.FunFact.Play
- Alexa.Joke.Play
- Alexa.Music.PlaySearchPhrase
- Alexa.Calendar.PlayTomorrow
- Alexa.Calendar.PlayToday
- Alexa.Calendar.PlayNext
- Alexa.Date.Play
- Alexa.CleanUp.Play
- Alexa.ImHome.Play

Follow these [instructions](../wiki/Developers%3A-Sequence-Discovery) to discover more sequences and please update this list!

## Alexa Routines 

(versions >= 1.0.0)

Running Alexa Routines is now supported. Routines are automations setup inside the Alexa App.
Please create them using the Alexa [app](https://www.amazon.com/gp/help/customer/display.html?nodeId=G202200080) and ensure they are **enabled**. This is now exposed through the media_player.play_media service when the `media_content_type` is set to `routine`
Example json:

```json
{
  "entity_id": "media_player.alexa",
  "media_content_id": "Goodnight",
  "media_content_type": "routine"
}
```

Example script to use a Routine called Radio Paradise that is set to play the radio station Radio Paradise from TuneIn on All Speakers

```yaml

script:
  radioparadise:
    alias: Play Radio Paradise
    icon: "mdi:play"
    sequence:
    - service: media_player.play_media
      data:
        media_content_id: Radio Paradise # Routine name in Alexa app, this is set to play on All Speakers
        media_content_type: routine
      target:
        entity_id: media_player.den_echo_dot # need to select a default player
    mode: single
```

Lovelace card

```yaml
type: entities
entities:
  - action_name: Play
    entity: script.radioparadise
  - action_name: Stop
    entity: script.stopmusic
show_header_toggle: false
title: Radio Paradise

```


## Triggering a skill 

(versions >= 2.7.0)

```yaml
- alias: Trigging a skill.
  initial_state: "on"
  trigger:
    platform: state
    entity_id: input_boolean.start_my_car
    to: "on"
  condition: []
  action:
    - service: media_player.play_media
      data:
        media_content_id: <Skill ID>
        media_content_type: skill
      target:
        entity_id: media_player.my_echo_dot
```

You can find skill ID's by inspecting the JSON when navigating to https://alexa.amazon.com and clicking on skills.

> Note: At the moment we do not collect a list of Skill IDs. However, for common skills please feel free to add their IDs to this wiki.

### Common Skill IDs
- BBC: amzn1.ask.skill.d0f09984-4805-4275-a118-d7f63f45fa55
- NPR: amzn1.ask.skill.8e0fbda3-b70c-481d-878f-a2e5e17158c9
- Jeopardy: amzn1.echo-sdk-ams.app.6d474311-b5aa-4f47-a97b-1036bc3e1954
- Question of the Day: amzn1.ask.skill.0f26244c-7411-4c2c-8401-d808c57eedef


This functionality is intended to be used with [Alexa Actions](https://github.com/keatontaylor/alexa-actions), a guide a custom skill designed to allow for actionable notifications from Home Assistant to your Alexa devices.

## Automatic updates

### HACS - Home Assistant Community Store 

(versions >= 1.3.0)

We support [HACS](https://hacs.xyz/).

1. Open HACS
2. Go to the Store and search for `Alexa Media`

## Guard Mode 

(versions >= 1.3.0)

Arm and disarm Alexa guard mode using an Alarm Control Panel. To arm, use `ARM_AWAY`. `ARM_HOME` is the same as `DISARM`. Please ensure you've enabled through the [Alexa app](https://www.amazon.com/b?ie=UTF8&node=18021383011).  You can find more instructions on integrating with Home Assistant [here](https://www.vcloudinfo.com/2020/08/how-to-enable-alexa-guard-mode-via-home-assistant-using-presence-detection.html).

```yaml
# Arms Alexa Guard.  
     - service: alarm_control_panel.alarm_arm_away
       entity_id: alarm_control_panel.alexa_guard # (or whatever yours is called)
```
```yaml
# Only Disarm if armed.  Otherwise, Exit out.
    - condition: state
      entity_id: alarm_control_panel.alexa_guard
      state: armed

    - service: alarm_control_panel.alarm_disarm
      entity_id: alarm_control_panel.alexa_guard # (or whatever yours is called)
```

I found that I needed to use my unique name plus use state: armed_away to detect if Guard was active. You can find your unique number by just reviewing your Entities in Developer Tools.

```yaml
# Only Disarm if armed.  Otherwise, Exit out.
    - condition: state
      entity_id: alarm_control_panel.alexa_guard_ # (or whatever yours is called)
      state: armed_away

    - service: alarm_control_panel.alarm_disarm
      entity_id: alarm_control_panel.alexa_guard_ # (or whatever yours is called)
```


We do not support any Guard notifications at the moment as the Alexa API does not provide an effective way to monitor.

## Switches 

(versions >= 1.4.0)

The component will create the following switches for each online media player.

1. switch.<media_player>_repeat_switch
2. switch.<media_player>_shuffle_switch
3. switch.<media_player>_do_not_disturb_switch [Do Not Disturb](https://www.amazon.com/gp/help/customer/display.html?nodeId=202101990)

Remark: If you are using any Includes during integration setup, you have to include the name of the switches for each switch the integration should create as well. Otherwise this switch is not created and excluded from setup.

Repeat and Shuffle are only available if the relevant music service supports them. Check against the Alexa App.

## Notifications 

(Alarms/Timers/Reminders)

(versions >= 2.3.0)

Each online media player that supports Notifications will create the following sensors:

1. sensor.<media_player>_next_alarm
2. sensor.<media_player>_next_timer
3. sensor.<media_player>_next_reminder

Remark: If you are using any Includes during integration setup, you have to include the name of the sensors for each sensor the integration should create as well. Otherwise this sensor is not created and excluded from setup.

This will give the date time value for the very next active notification that will trigger or None if nothing will trigger for that sensor. This date time value can be used by templates to trigger actions when the time passes.

Additional attributes are exposed:

- sorted_active - Sorted list of all active alarms for templating
- sorted_all - Sorted list of all alarms for templating
- recurrence - How often the alarm/reminder will recur
- reminder - For the Reminder sensor, this it the name of the reminder

We currently only support reading Notifications.

## clear_history service 

(versions >= 2.3.0)

This service can clear Alexa's voice history recordings. It cannot delete history entries without a recording. You have to still delete those manually in the Alexa app.

**Warning:** Using this service will cause issues for your `last_called` sensor since it will be deleting the records and triggering devices behind the scene. Use this service during times you don't need `last_called` to be accurate.

### Delete from certain accounts

With no service data, it will delete the last 50 entries for all accounts. If you want to selectively delete from an email account:

```json
{
  "email": ["email1", "email2"]
}
```

### Delete fewer entries than 50

Alexa has a hard limit of 50 per request, but you can select fewer.

```json
{
  "entries": 30
}
```

### Automation example

```
- alias: Clear Alexa History
  trigger:
    platform: time_pattern
    minutes: '/15'
  condition:[]
  action:
    - service: alexa_media.clear_history
```

## Discover and control devices connected to an Echo

Some recent Echo devices include an integrated temperature sensor and the ability to control Zigbee lights directly. Alexa Media Player can be configured to add these entities to Home Assistant.

### Setup
1. Install and configure Alexa Media Player as normal
2. Go to the Integrations page in Home Assistant
3. Press "Options" on the Alexa Media Player integration card
4. Check the box for "Include devices connected via Echo"
5. Press "Submit"

This will add new entities for each temperature sensor and light detected. Temperature sensors will be associated to the Echo device directly and should have a name of "[Echo name] Temperature". Light entities will _not_ be associated with the Echo device and should have a name that matches their current name in the Alexa app.

### Limitations
1. This will add devices connected directly to your Echo device. It will NOT add smart devices connected to Alexa via Skills.
2. If the emulated_hue integration is enabled, older Hue lights will be ignored and not added to HA. 
3. Only the temperature sensor of an Echo device is currently supported
4. If you change the state of lights via Alexa routines or via the Alexa app, you may notice a several minute delay before the Home Assistant entity is updated. This is a limitation of the Alexa API.
5. Alexa supports a limited number of colors and color temperatures. AMP will use the closest possible color to the requested color.

### Alexa Timers
The following template will give you the results of multiple Alexa Timers.
```
template:
  - sensor:
    - name: "Alexa Timer 1"
      icon: mdi:timer-outline
      state: >
          {% if state_attr("sensor.kitchen_original_next_timer", "sorted_active") != None %}
            {% set sorted_active = state_attr("sensor.kitchen_original_next_timer", "sorted_active") | from_json %}
            {% if sorted_active[0] in sorted_active %}
              {{ (sorted_active[0][1].triggerTime|int /1000 -  (as_timestamp(now()))) | timestamp_custom('%H:%M:%S', false)}}
            {% else %}unavailable{% endif %}
          {% else %}unavailable{% endif %}   
      attributes:
        label: >
          {% if state_attr("sensor.kitchen_original_next_timer", "sorted_active") != None %}
            {% set sorted_active = state_attr("sensor.kitchen_original_next_timer", "sorted_active") | from_json %}
            {% if sorted_active[0] in sorted_active %}
              {{ sorted_active[0][1].timerLabel }}
            {% else %}unavailable{% endif %}
          {% else %}unavailable{% endif %}    
    - name: "Alexa Timer 2"
      icon: mdi:timer-outline
      state: >
          {% if state_attr("sensor.kitchen_original_next_timer", "sorted_active") != None %}
            {% set sorted_active = state_attr("sensor.kitchen_original_next_timer", "sorted_active") | from_json %}
            {% if sorted_active[1] in sorted_active %}
              {{ (sorted_active[1][1].triggerTime|int /1000 -  (as_timestamp(now()))) | timestamp_custom('%H:%M:%S', false)}}
            {% else %}unavailable{% endif %}
          {% else %}unavailable{% endif %}   
      attributes:
        label: >
          {% if state_attr("sensor.kitchen_original_next_timer", "sorted_active") != None %}
            {% set sorted_active = state_attr("sensor.kitchen_original_next_timer", "sorted_active") | from_json %}
            {% if sorted_active[1] in sorted_active %}
              {{ sorted_active[1][1].timerLabel }}
            {% else %}unavailable{% endif %}
          {% else %}unavailable{% endif %}       
```
![image](https://github.com/custom-components/alexa_media_player/assets/52110065/94066b81-2076-467c-a235-8264b4aea6f6)

## Fire TV (Cube): Controlling external Speakers

If you are trying to use this plugin to control a Fire TV (Cube) that is connectected to external speakers (i.e. through HDMI => TV => optical out => Receiver), you won't be able to control the volume. The same would be the case if you use the TVs internal speakers.

However, there is a workaround that is usable on the Cube, as it is able control IR devices and also comes with the little "remote blaster":
1. Make sure you can control your TV (and Receiver) using the Cube (Settings -> Device Control). You will also run through this when connecting your Cube for the first time (or after a factory reset). After completing it, the devices (TV + Receiver, if any) should show up in your Alexa App.
2. Setup (4) routines for "TV on/off" (Individual device(s)) and "Volume Up/Down" (Fire TV menu) in your Alexa App. Don't use volume steps of 1 or Alexa will ignore most of the commands if you smash the button too fast.
3. Create scripts to call these routines:
```yaml
alias: Fernseher an
sequence:
 - service: media_player.play_media
    data:
     media_content_id: Fernseher an # name from Alexa App
      media_content_type: routine
    target:
      entity_id: media_player.fire_tv_cube
mode: single
icon: mdi:television

alias: Fernseher aus
sequence:
  - service: media_player.play_media
    data:
      media_content_id: Fernseher aus
      media_content_type: routine
    target:
      entity_id: media_player.fire_tv_cube
mode: single
icon: mdi:television-off

alias: Fernseher lauter
sequence:
  - service: media_player.play_media
    data:
      media_content_id: Fernseher lauter
      media_content_type: routine
    target:
      entity_id: media_player.fire_tv_cube
mode: single
icon: mdi:volume-plus

alias: Fernseher leiser
sequence:
  - service: media_player.play_media
    data:
      media_content_id: Fernseher leiser
      media_content_type: routine
    target:
      entity_id: media_player.fire_tv_cube
mode: single
icon: mdi:volume-minus
```
4. Create buttons in the UI to call the scripts

Now you can create a media player interface like this:
![grafik](https://user-images.githubusercontent.com/71088451/156053424-04dcc8f8-eb45-4fdd-9de5-c78510cedb94.png)

## Uninstalling Integration

If you wish to uninstall this integration:
1. Remove the integration from your Integrations page, under Configuration > Integrations.
2. Remove any configuration from your configuration.yaml. If you do not, you will get an error message every time you restart Home Assistant that says 'error setting up alexa_media'.
3. Click Uninstall on the component in HACS. This step will delete the custom_component files.  
4. Manually delete any .pickle files from /config/.storage. 
5. (>= 3.4.2) Deregister Amazon Media Player from the Alexa app under [Amazon devices](https://www.amazon.com/hz/mycd/digital-console/devicedetails?deviceFamily=ALEXA_APP) (Manage my devices).

## In development

**PLEASE NOTE: These features are not in the main release and are for testing only. Check the [`dev` branch](https://github.com/custom-components/alexa_media_player/tree/dev) if you want to try it. We may not be able to help you with configuration questions as we'll be focusing on getting it ready for release, but appreciate bug reports.**



# Guides

## In German
There is a video tutorial how to install and configure this component available in german at youtube: https://youtu.be/giyo6Pv3GLo
## In English
Here is a YouTube Play list by 3ATIVE for: Setup (install) | Controlling devices (Node-Red) | advanced TTS and more: https://www.youtube.com/playlist?list=PLWRTMby105biP9gE08iGLab1FP6n7_mka