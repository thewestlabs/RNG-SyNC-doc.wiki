### Configuring MQQT   

Enable the MQQT toggle button, enter your server address, client username and password of your local MQQT and press save. The device should reboot in a few seconds.

<img width="300" alt="Screenshot 2022-12-26 at 4 04 55 PM" src="https://user-images.githubusercontent.com/111796612/209610163-48e00cb8-af04-4189-95ab-84fd06ba41ec.png">

### Home Assistant

For creating dashboard using MQQT, add the following to your home assistant `configuration.yaml`.

```yaml
mqtt:
  sensor:
    - name: "Battery voltage"
      state_topic: "rngsolar"
      unit_of_measurement: "V"
      value_template: "{{ value_json.battery_voltage }}"
    - name: "Battery SOC"
      state_topic: "rngsolar"
      unit_of_measurement: "%"
      value_template: "{{ value_json.battery_percentage }}"
    - name: "Solar power"
      state_topic: "rngsolar"
      unit_of_measurement: "W"
      value_template: "{{ value_json.pv_power }}"
    - name: "Load power"
      state_topic: "rngsolar"
      unit_of_measurement: "W"
      value_template: "{{ value_json.load_power }}"
    - name: "Power generation today"
      state_topic: "rngsolar"
      unit_of_measurement: "Wh"
      value_template: "{{ value_json.power_generation_today }}"
    - name: "Power consumption today"
      state_topic: "rngsolar"
      unit_of_measurement: "Wh"
      value_template: "{{ value_json.power_consumption_today }}"
    - name: "Temperature"
      state_topic: "rngsolar"
      unit_of_measurement: "°F"
      value_template: "{{ value_json.controller_temperature }}"
```

If you want to toggle Fahrenheit to Celsius, you can do that easily from the Home tab in the BLE app.


