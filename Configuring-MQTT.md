### Configuring MQTT   

Enable the MQTT toggle button, enter your server address, client username and password of your local MQTT and press save. The device should reboot in a few seconds.

<img width="300" alt="Screenshot 2023-01-26 at 12 25 06 AM" src="https://user-images.githubusercontent.com/111796612/214789178-29e34a11-7853-45cd-b65f-2cd842046099.png">  
 
_**Note:**_ Its recommended to use IP address instead of host name (ie, `homeassistant.local`) as I've seen Pico W struggling to resolve host name.

### Home Assistant

For creating dashboard using MQTT, add the following to your home assistant `configuration.yaml`.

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
