This is a list of known endpoints.  This can be discovered by debugging https://alexa.amazon.com.

* https://alexa.amazon.com/api/bootstrap
* https://alexa.amazon.com/api/devices-v2/device
* https://alexa.amazon.com/api/wake-word
* https://alexa.amazon.com/api/device-preferences
* https://alexa.amazon.com/api/get-languages
* https://alexa.amazon.com/api/activities?startTime=&size=10&offset=1
* https://alexa.amazon.com/api/behaviors/automations
* https://alexa.amazon.com/api/dnd/device-status-list
* https://alexa.amazon.com/api/cards?limit=50
* https://alexa.amazon.com/api/amazon-music-benefits?customerId=XXX&deviceSerialNumber=XXX&deviceType=XXX
* https://alexa.amazon.com/api/featureaccess-v3 (post)
* https://alexa.amazon.com/api/household
* https://alexa.amazon.com/api/device-wifi-details?deviceSerialNumber=XXX&deviceType=XXX
* https://alexa.amazon.com/api/wake-words-locale?deviceSerialNumber=XXX&deviceType=XXX&softwareVersion=XXX
* https://alexa.amazon.com/api/dnd/schedule?deviceType=XXX&deviceSerialNumber=XXX

# Notifications
* https://alexa.amazon.com/api/notifications (list all notifications)
* https://alexa.amazon.com/api/notifications/[id] (specific notification)

Shared fields
```
id: f"{deviceType}-{deviceSerialNumber}-{notificationIndex}"
status: ON|OFF
version: appears to iterate as changes are made to the same id
```

There are three types of Notifications based on `type`

## Alarm
`originalDate` and `originalTime` are the time it will trigger displayed in local time. 
Snooze not investigated yet.

### recurringPattern
Alarms appear to be able to repeat

```python
  {
    None: "Never Repeat",
    "P1D": "Every day",
    "XXXX-WE": "Weekends",
    "XXXX-WD": "Weekdays",
    "XXXX-WXX-1": "Every Monday",
    "XXXX-WXX-2": "Every Tuesday",
    "XXXX-WXX-3": "Every Wednesday",
    "XXXX-WXX-4": "Every Thursday",
    "XXXX-WXX-5": "Every Friday",
    "XXXX-WXX-6": "Every Saturday",
    "XXXX-WXX-7": "Every Sunday"
}
```

## Reminder
Will speak or display and smspush `reminderLabel` on completion.
`alarmTime` is timestamp when it will trigger.

## Timer
```
status: ON|OFF|PAUSED
counts down based on `remainingTime` in ms
```

# Player
* https://alexa.amazon.com/api/np/queue?deviceSerialNumber=XXX&deviceType=XXX&size=25
* https://alexa.amazon.com/api/np/player?deviceSerialNumber=XXX&deviceType=XXX&screenWidth=1402&lemurId=XXX&lemurDeviceType=XXX
* https://alexa.amazon.com/api/media/historical-queue?deviceSerialNumber=XXX&deviceType=XXX&size=50&offset=-1

# Lists (brackets means replace with value)
* https://alexa.amazon.com/api/namedLists
* https://alexa.amazon.com/api/namedLists/[List itemId]/items?startTime=&endTime=&completed=&listIds=[List itemId]

## item json
```json
 {
"completed": false,
"createdDateTime": 1567557744041,
"customerId": null,
"id": "[Item ID]",
"listId": "[List itemId]",
"shoppingListItem": true,
"updatedDateTime": 1567557744041,
"value": "batteries",
"version": 1
},
```
## Update item (put)
* https://alexa.amazon.com/api/namedLists/[List itemId]/item/[id] PUT with json of the object with added `lastLocalUpdatedDate: 1568015674666`

## Delete item (delete)
* https://alexa.amazon.com/api/namedLists/[List itemId]/item/[id]
```json
{
"id": "[itemId]",
"listId": "[List itemId]",
"value": "batteries"
}
```
### Websocket updates
Received websocket command: PUSH_LIST_ITEM_CHANGE : {'destinationUserId': 'A**********3EG', 'listId': '[List itemId]', 'eventName': 'itemCreated', 'version': 1, 'listItemId': '[itemId]'}

# Smarthome
* https://alexa.amazon.com/api/phoenix/group (Alexa Whole-House Audio Groups)

# Whole Home Audio (lemur)
* https://alexa.amazon.com/api/lemur

# Alexa Guard (phoenix) (PUT for set) ([issue](https://github.com/keatontaylor/alexa_media_player/issues/186))
* https://alexa.amazon.com/api/phoenix/state

# Amazon Devices (for viewing registered apps, etc.) 
see https://www.amazon.com/hz/mycd/myx#/home/devices/1

* https://www.amazon.com/hz/mycd/ajax (POST)