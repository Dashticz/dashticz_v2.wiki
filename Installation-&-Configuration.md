## Installation
To install Dashticz v2.0, download the latest version from [Dashticz V2 on Github](https://github.com/robgeerts/dashticz_v2). Create a map in the domoticz\www\<subfolder>, for example **domoticz\www\dashboard ** and unzip all the files in that folder.

Go to the domoticx\www\<subfolder>\custom folder, copy CONFIG_DEFAULT.js to CONFIG.js and insert the IP-address of Domoticz without a trailing slash; e.g.: http://192.168.1.3:8084

`var _HOST_DOMOTICZ	  	= 'http://192.168.1.3:8084';`

In a internet browser you can now access Dashticz by accessing `http://192.168.1.3:8084/<subfolder>/index.html `
Further configuration can be done and will be converd in the Configuration section. 


## Configuration
All of the configuration is done in the \domoticz\www\<subfolder>\custom\CONFIG.js file. The next part explains the basic options.
```
var _LANGUAGE		= 'nl_NL'; //or: en_US, fr_FR, hu_HU, sw_SW
var _HOST_DOMOTICZ	= 'http://192.168.1.3:8084';
var _DOMOTICZ_REFRESH	= 5; //in seconds
```

| Parameter | Description |
| :---         | :---      |
| var _LANGUAGE | can be used to select the Dutch (nl_NL),English language (en_US), French (fr_FR), Hungarian (hu_HU) or Swedish (sw_SW)|
| var _HOST_DOMOTICZ | is the URL to your Domoticz installation (with the correct PORT address) |
| var_DOMOTICZ_REFRESH | the refresh rate of Dashticz v2.0 to get information from Domoticz |


## Custom configuration
```
/*
IF YOU HAVE A MEDIABOX FROM ZIGGO (HORIZON), COPY SWITCH_HORIZON.PHP ON A WEBSERVER INSIDE YOUR NETWORK AND CHANGE THE IP.
ENTER THE PATH TO THIS FILE BELOW.
*/
 
var _HOST_ZIGGO_HORIZON	  	= ''; //e.g. http://192.168.1.3/domoticz/switch_horizon.php';
var _APIKEY_WUNDERGROUND  	= '';
var _WEATHER_CITY 		= 'Eindhoven';
var _WEATHER_CITYNAME 		= ''; //show a different city name, leave empty if same as _WEATHER_CITY
var _WEATHER_COUNTRY 		= 'NL';
var _USE_AUTO_POSITIONING 	= true; //don't want to configure positions, use auto positioning
var _USE_FAVORITES		= true; //only used when using auto positioning
var _HIDE_SECONDS_IN_CLOCK	= false; //do not show the seconds in the clock
var _HIDE_MEDIAPLAYER_WHEN_OFF  = false; //when you have a mediaplayer connected, hide it if nothing is playing
var _NEWS_RSSFEED		= 'http://www.nu.nl/rss/algemeen';
var _USE_FAHRENHEIT		= false;
var _USE_BEAUFORT 		= true; //Bft instead of m/s
var _TRANSLATE_SPEED 		= false; //windspeed, north northwest instead of NNW
var _STANDBY_AFTER_MINUTES	= false; //enter amount of minutes like: 5 (5 minutes)
var _SCROLL_NEWS_AFTER 		= 7000; //milliseconds, so 7000 is 7 seconds
var _SHOW_LASTUPDATE 		= true;
var _LASTUPDATE_FORMAT 		= 'DD-MM-YY HH:mm';
var _SCREENSLIDER_EFFECT 	= 'slide'; //'slide' or 'fade' or 'cube' or 'coverflow' or 'flip'
 
var _APIKEY_MAPS		= '';
var _MAPS_LATITUDE		= '';
var _MAPS_LONGITUDE		= '';
 
var _STANDBY_CALL_URL           = 'http://127.0.0.1/cgi-bin/screen_brightness.cgi?brightness=20'; //adjust brightness raspberry touchscreen, leave empty if not used
var _END_STANDBY_CALL_URL       = 'http://127.0.0.1/cgi-bin/screen_brightness.cgi?brightness=250'; //adjust brightness raspberry touchscreen, leave empty if not used
```


| Parameter | Value | Description |
| :---      | :---  | :---        |
| var _HOST_ZIGGO_HORIZON | [ZIGGO URL] | (Only Dutch users) If you have a Ziggo Horizon box, you can add this here |
| var _APIKEY_WUNDERGROUND | [API KEY] | Put here your API key for Wundergrond Weather |
| var _WEATHER_CITY | [CITY] | Put here your weather city |
| var _WEATHER_COUNTRY |[COUNTRY]| Put here your weather country |
| var _USE_AUTO_POSITIONING | true / false | Make use of auto positioning for the Domoticz Favorites |
| var _USE_FAVORITES | true / false | If use auto positioning, then this item should be TRUE |
| var _HIDE_SECONDS_IN_CLOCK | true / false | Show the seconds of the clock |
| var _HIDE_MEDIAPLAYER_WHEN_OFF | true / false | When you have a mediaplayer connected, hide it when nothing is playing |
| var _NEWS_RSSFEED | [RSSFEED URL] | e.g. 'http://www.nu.nl/rss/algemeen' |
| var _USE_FAHRENHEIT | true / false | Select temperature in Celcius (Default) of Fahrenheit |
| var _USE_BEAUFORT | true / false | Use Bft instead of m/s for windspeed |
| var _TRANSLATE_SPEED | true / false; | For windspeed use north northwest instead of NNW |
| var _STANDBY_AFTER_MINUTES | false / [MINUTES] | Enter the amount of minutes like: 5 (5 minutes) |
| var _SCROLL_NEWS_AFTER | [MILLISECONDS] | Enter the ammount in milliseconds, so 7000 is 7 seconds (delay) |
| var _SHOW_LASTUPDATE | true / false | Show when the device is updated for the last time |
| var _LASTUPDATE_FORMAT | 'DD-MM-YY HH:mm' | What is de date / time format of the Last Update |
| var _SCREENSLIDER_EFFECT | 'slide' or 'fade' or 'cube' or 'coverflow' or 'flip'| Control which Screenslider effect you prefer |
| var _APIKEY_MAPS | APIKEY | API Key to use with the Google Maps functionality |
| var _MAPS_LATITUDE | LATITUDE | Enter the Latitude to use within Google Maps |
| var _MAPS_LONGITUDE | LONGITUDE | Enter the Longitude to use within Google Maps |
| var _STANDBY_CALL_URL | [URL] | Enter the url for adjusting the brightness when entering stand-by mode |
| var _END_STANDBY_CALL_URL | [URL] | Enter the url for adjusting the brightness when exiting stand-by mode |