## Installation
To install Dashticz v2.0, download the latest version from [Dashticz V2 on Github](https://github.com/robgeerts/dashticz_v2). Create a map in the domoticz\www\<subfolder>, for example **domoticz\www\dashboard ** and unzip all the files in that folder.

Go to the domoticx\www\<subfolder>\custom folder, copy CONFIG_DEFAULT.js to CONFIG.js and insert the IP-address of Domoticz without a trailing slash; e.g.: http://192.168.1.3:8084

`var _HOST_DOMOTICZ	  	= 'http://192.168.1.3:8084';`

In a internet browser you can now access Dashticz by accessing `http://192.168.1.3:8084/<subfolder>/index.html `
Further configuration can be done and will be converd in the Configuration section. 

## Configuration
All of the configuration is done in the \domoticz\www\<subfolder>\custom\CONFIG.js file. The next part explains the basic options.

