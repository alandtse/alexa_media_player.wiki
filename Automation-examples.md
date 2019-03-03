## TTS:
Send TTS message after a sensor change:
_(Be sure to use 'data_template:' when templating.)_

scripts.yaml
```yaml
doorbell:
  alias: Doorbell
  sequence:
  - service: media_player.alexa_tts
    data_template:
      entity_id: media_player.downstairs
      message: -> ' Ding-Dong. Someone is at the door.'
  - service: media_player.alexa_tts
    data_template:
      entity_id: media_player.upstairs
      message: -> ' Ding-Dong. Someone is at the door.'
```
automation.yaml
```yaml
- id: washing_machine_finished
  alias: Washing machine klaar
  trigger:
  - entity_id: sensor.washing_machine
    platform: state
    from: Washing
    to: Not washing
  action:
  - service: media_player.alexa_tts
    data_template:
      entity_id: media_player.downstairs
      message: -> 'Yo.. The washing machine is finished. Get off the couch.'
```
Templating also works in script/automation:
```yaml
remco_home:
  alias: Remco comes home
  sequence:
  - wait_template: '{{ is_state(''sensor.broadlink_s1c_sliding_door'', ''open'') }}'
    timeout: 00:08:00
  - delay: 00:00:12
  - data_template:
      entity_id: media_player.downstairs
      message: -> 'Hello Remco. Welcome home. Cherry is {% if is_state("device_tracker.cherry",
        "home") -%} also at home. {%- else -%} not at home. {%- endif %} The temperature
        inside is {{ states("sensor.broadlink_sensor_temperature") }} degrees. And
        outside it is {{ states("sensor.weather_temperature") }} degrees.'
    service: media_player.alexa_tts
```

```yaml
remco_woke_up:
  sequence:
  - data_template:
      entity_id: media_player.upstairs
      message: -> 'Hello Remco. Goodmorning. The temperature outside is {{ states("sensor.weather_temperature")
        }} degrees. There will be {% if states("sensor.weather_precipitation") ==   '0.0'  -%}
        no rain today. {%- else -%} {{states("sensor.weather_precipitation")}} milimeter
        of rain today, bring an umbrella. {%- endif %} Your first calendar item is;
        {{ states("sensor.next_appoint_remco_message") }}, at {{ states("sensor.next_appoint_remco_tijd")
        }}. Your Travel time to work is approximatly {{ states("sensor.waze_travel_time")
        }} minutes if you take {{ states.sensor.waze_travel_time.attributes.route
        }}. Have a nice day'
    service: media_player.alexa_tts
```
## Routines:
First make a routine in the Alexa App. Make the invocation, the same phrase you want to use in the _media_content_id:_.
You can let Alexa read your flash briefing, news, traffic, the weather, your next calendar event, random/custom phrases and all other features available in the Alexa App under Routines. With the _entity_id_ , you can set wich echo will carry out the routine.

scripts.yaml
```yaml
remco_awake:
  alias: Remco woke up
  sequence:
  - data:
      entity_id: media_player.upstairs
      media_content_id: remcowakeup
      media_content_type: routine
    service: media_player.play_media
  - wait_template: '{{ is_state(''sensor.broadlink_s1c_living_room_door'', ''open'') }}'
  - data:
      entity_id: media_player.downstairs
      media_content_id: remcodownstairs
      media_content_type: routine
    service: media_player.play_media
```
## Sequence commands:
Look for available sequences in [Sequence commands](https://github.com/keatontaylor/custom_components/wiki#sequence-commands-versions--100)
This is case sensitive, so copy it exactly as it is in the list.

automation.yaml
```yaml
- id: Remco_welcome_home
  trigger:
  - platform: state
    entity_id: device_tracker.remco
    to: home
  action:
  - wait_template: '{{ is_state(''sensor.broadlink_s1c_sliding_door'', ''open'') }}'
  - data:
      entity_id: media_player.downstairs
      media_content_id: Alexa.ImHome.Play
      media_content_type: sequence
    service: media_player.play_media
  condition: []
```