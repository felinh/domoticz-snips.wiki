Welcome to the domoticz-snips wiki!

This code is linked to the SNIPS APPS [DomoticzLightAndScene](https://console.snips.ai/store/fr/skill_N0Q2w5bKmxv)


steps of the code: 
* use SNIPS to get the action (on or Off) and the object of the action (eg 'TV')
* get all switch names with [Domoticz_API/JSON_URL](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s)
* get all scenes names with [Domoticz_API/JSON_URL](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s)
* match object of the action with the list of switches/scenes retreived (jellyfish  lib)
* apply the related command  with [Domoticz_API/JSON_URL](https://www.domoticz.com/wiki/Domoticz_API/JSON_URL%27s)

during assistant installation, you will be asked to fill 2 parameters: domoticz_ip, domoticz_port, otherwise (due to a plateform bug create manually your config.ini:
`[global]`
`[secret]`
`domoticz_ip=xx.xx.xx.xx`
`domoticz_port=8080`
in /var/lib/snips/skills/domoticz-snips