### Configuring MQTT & Home Assistant

Enable the MQTT toggle button, enter your server address, client username and password of your local MQTT and press save. The page should refresh in a few seconds.

<table><tr>
<td>
<img width="280" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/48d881cc-db6f-4f0e-9c42-2eeca5e72a98">  
</td>
<td>
<img width="420" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/b3d0ecef-7c07-48e6-9eef-bc2eeb9279bd">
</td>
</tr></table>

 
If you have turned on auto discovery, wait for a minute and you should be able to see the device in home assistant (Go to Settings > Devices > MQTT and look for Renogy). If you purchased the device before Nov 2023 [read this](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/MQTT-on-older-devices).

_**Notes:**_ 
- Its recommended to use IP address instead of host name (ie, not `homeassistant.local`) as I've seen Pico W struggling to resolve host name.
- If you are using multiple RNG SyNC units, remember to give different MQTT topic names to the each unit (ex: rngsync01, rngsync02 etc).
- If you think any entities are missing, try running MQTT discovery again from the app.

### Manually configuring

If you want to manually configure MQTT in Home Assistant, follow these steps [Manually configuring MQTT](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Manual-configuration#manually-configuring-mqtt)


### Next

* [Configure PVOutput](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-PVOutput)
* [Configure Custom Logging](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-custom-logging)
* [Troubleshooting](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Troubleshooting)
