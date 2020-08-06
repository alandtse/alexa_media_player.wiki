This is the custom card:

https://github.com/gadgetchnnel/lovelace-text-input-row 

Create a broadcast script:

````
instant_message:
  sequence:
  - service: notify.alexa_media
    data_template:
       target: "{{ states('input_select.message_target') }}"
       data:
         type: announce
       message: "{{ states('input_text.text1') }}"
````
Create an Input_Text where you can enter the text which has to be broadcasted:
````
input_text:
  text1:
    name: manual_message
    initial: 'Enter your text here'
````
The input_select provides the speakers or the speaker groups:
````
input_select:  
  message_target:
    name: 'My broadcast message'
    options:
      - "media_player.unten" #single echo device
      - "media_player.haus"  #echo device group
    initial: "media_player.haus"
    icon: mdi:speaker-wireless
````
The lovelace code for the input row card:
````
entities:
  - entity: input_text.text1
    name: Alexa Broadcast
    type: 'custom:text-input-row'
  - entity: input_select.message_target
    name: Select Alexa Device
  - action_name: Execute...
    icon: 'mdi:voice'
    name: ' '
    service: script.instant_message
    type: call-service
type: entities
````

In this example I created a speaker group in Alexa called "Haus" and added all the speakers to it, which should be used when broadcasting.
You can create different groups in Home Assistant too, which can also be used.