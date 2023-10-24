### Configuring MQTT & Home Assistant

Enable the MQTT toggle button, enter your server address, client username and password of your local MQTT and press save. The dpage should refresh in a few seconds.

<table><tr>
<td>
<img width="280" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/48d881cc-db6f-4f0e-9c42-2eeca5e72a98">  
</td>
<td>
<img width="400" alt="Screenshot 2023-10-23 at 9 45 22 PM" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/e73e8964-8d4a-4559-bb68-435d1754e967">
</td>
</tr></table>



 
If you have turned on auto discovery, wait for a minute and you should be able to see the device in home assistant (Go to Settings > Devices and look for Renogy). 
_**Note:**_ Its recommended to use IP address instead of host name (ie, not `homeassistant.local`) as I've seen Pico W struggling to resolve host name.

### Manually configuring

If you are using an older model without discovery, manually create entities by adding the following to your home assistant `configuration.yaml`. (Or contact the store for a free firmware upgrade)

```yaml
mqtt:
  sensor:
    - name: "Battery voltage"
      state_topic: "rngsolar"
      unit_of_measurement: "V"
      device_class: "voltage"
      value_template: "{{ value_json.battery_voltage }}"
    - name: "Battery SOC"
      state_topic: "rngsolar"
      unit_of_measurement: "%"
      device_class: "battery"
      value_template: "{{ value_json.battery_percentage }}"
    - name: "Solar power"
      state_topic: "rngsolar"
      unit_of_measurement: "W"
      device_class: "power"
      value_template: "{{ value_json.pv_power }}"
    - name: "Solar current"
      state_topic: "rngsolar"
      unit_of_measurement: "A"
      device_class: "current"
      value_template: "{{ value_json.pv_current }}"
    - name: "Power generation today"
      state_topic: "rngsolar"
      unit_of_measurement: "Wh"
      device_class: "energy"
      value_template: "{{ value_json.power_generation_today }}"
    - name: "Temperature"
      state_topic: "rngsolar"
      unit_of_measurement: "°F"
      device_class: "temperature"
      value_template: "{{ value_json.controller_temperature }}"
```
There are more fields like `charging_status`, `pv_voltage`, `power_consumption_today`, `battery_current`, `load_current`, `load_power` etc. Learn more about device classes [here](https://www.home-assistant.io/integrations/sensor). If you want to toggle Fahrenheit and Celsius, you can easily do that from the Home tab in the BLE app. 


### Next

* [Configure PVOutput](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-PVOutput)
* [Configure Custom Logging](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-custom-logging)
