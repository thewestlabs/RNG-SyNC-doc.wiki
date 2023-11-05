## MQTT Legacy configuration


If you are using an older model without discovery (before Nov 2023), manually create entities by adding the following to your home assistant `configuration.yaml`. (Or contact the store for a free firmware upgrade)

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
There are more fields like `charging_status`, `pv_voltage`, `power_consumption_today`, `battery_current`, `load_current`, `load_power` etc. Learn more about device classes [here](https://www.home-assistant.io/integrations/sensor).