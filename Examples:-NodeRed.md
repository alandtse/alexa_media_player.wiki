# NodeRed integration

![](https://github.com/skippy-oz/files-photos/blob/master/Alexa_NodeRes.jpg)



Change the Service to match the Alex Device name i.e. alexa_media_XXXXXXXX_echo_dot
 
This is the Json data String for 'Data'  

`{
    "message": "{{payload}}",
    "data": {
            "type": "announce"
            },
    "target": "{{service}}"
}`