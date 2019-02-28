Welcome to the alexa media player wiki!

# What This Is:
This topic and this post is a place I hope to use to collaborate with enthusiastic Home Assistant users that want to see this component become the best it possibly can be. What I hope for is that we can each test and debug features within our skill set to make sure that once submitted for code review to be integrated into an official home assistant component that it will be a seamless experience for all users that wish to enable it.

For anyone who wishes to install the custom component be aware that this component is absolutely still a work in progress and may have currently unforeseen issues. With that said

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

### Known working languages for TTS:
* US English
* [Italian](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/1334)
* [Mexican Spanish](https://community.home-assistant.io/t/echo-devices-alexa-as-media-player-testers-needed/58639/1431)

## Online status of devices
Additional attribute to tell you if the Alexa device is online (extremely useful if you want to send a TTS after one has come back online (such as one in a vehicle)

## Last called device (versions >= 0.10.0)
Each device will report whether it is the `last_called` or not. This allows us to identify the device that was called according to the Alexa Activities API.

## Sequence commands (versions >= 1.0.0)
Alexa accepts certain sequences and this is what provides TTS and play_media. This is now exposed through the media_player.play_media service when the `media_content_type` is set to `sequence` 

Example json:
```json
{
  "entity_id": "media_player.alexa",
  "media_content_id": "Alexa.Joke.Play",
  "media_content_type": "sequence"
}
```
Supported sequences (may be region specific):
* Alexa.Weather.Play
* Alexa.Traffic.Play
* Alexa.FlashBriefing.Play
* Alexa.GoodMorning.Play
* Alexa.GoodNight.Play
* Alexa.SingASong.Play
* Alexa.TellStory.Play
* Alexa.FunFact.Play
* Alexa.Joke.Play
* Alexa.Music.PlaySearchPhrase
* Alexa.Calendar.PlayTomorrow
* Alexa.Calendar.PlayToday
* Alexa.Calendar.PlayNext
* Alexa.CleanUp.Play
* Alexa.ImHome.Play

Follow these [instructions](../wiki/Sequence-Discovery) to discover more sequences and please update this list!

## Automation routines (versions >= 1.0.0)
Running Alexa automation routines is now supported.  Please create them using the Alexa [app](https://www.amazon.com/gp/help/customer/display.html?nodeId=G202200080) and ensure they are **enabled**.  This is now exposed through the media_player.play_media service when the `media_content_type` is set to `routine` 
Example json:
```json
{
  "entity_id": "media_player.alexa",
  "media_content_id": "Goodnight",
  "media_content_type": "routine"
}
```
**Note: There are currently a few bugs with running routines if you have non-utterance routines or have routines with a single action.** Please follow the [instructions](https://github.com/keatontaylor/custom_components/issues/90#issuecomment-466763034) to manually update your alexapy library.
## In development
### Custom_updater (versions >= 1.1.0)
We now support [custom_updater](https://github.com/custom-components/custom_updater).

Add this to your configuration:
```yaml
custom_updater:
  component_urls:
# Dev build (unstable)
    - https://raw.githubusercontent.com/keatontaylor/custom_components/next/custom_components.json
# Released build
    - https://raw.githubusercontent.com/keatontaylor/custom_components/master/custom_components.json
```
### `update_last_called` service (versions >= 1.1.0)
You can now force a last_called update with the `alexa_media.update_last_called` service .  This is intended to be used in scripts/automations to get the latest data.
With no service data, it will refresh all accounts. If you want to selectively refresh an email account:
```json
{
  "email" : ["email1", "email2"]
}