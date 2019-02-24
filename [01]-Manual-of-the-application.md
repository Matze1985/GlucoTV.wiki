# Settings
![Settings](https://github.com/Matze1985/GlucoTV/blob/master/script.glucotv/resources/screenshot-02.jpg)
## URL
* Input URL for Nightscout
## Option
### Alarm 
**Values:** On and Off **Default:** Off
* For fully working option add in your Azure or Heroku app settings: `BG_TARGET_BOTTOM` & `BG_TARGET_TOP` or `BG_HIGH` & `BG_LOW` with a mg/dl value
* For more than 10 minutes, every minute is followed by an alarm for missed values
* Alarm working without playing video and music currently, the sound comes from the notification dialog only


