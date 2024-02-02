## Manualy deploying firmware to Pico W

  1. Connect Pico to your laptop while pressing BOOTSEL button and copy the firmware [uf2](https://micropython.org/download/rp2-pico-w/rp2-pico-w-latest.uf2) file to Pico. (Pico will now restart and will disappear from file system)
  2. Download and install thonny editor ([thonny.org](https://thonny.org/)), enable View -> File
  3. Download and unzip the RNG-SyNC source code provided with your order.
  4. Connect Pico to laptop (do not press BOOTSEL now), select Pico device on Thonny bottom menu and press 'Stop' button.
  5. Upload the entire code to your Pico W using Thonny editor .
<table>
<tr><td>
<img width="360" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/f5d6d0eb-7908-4a65-be00-3880dcc578db">
</td>
<td><img width="400" src="https://github.com/thewestlabs/RNG-SyNC-doc/assets/111796612/1fe46954-1631-4d4e-a119-23d387fede1b" /></td></tr>
</table>

  6. Connect the module to your Rover and configure using [Bluetooth app](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/BLE-App)

## Manually configuring MQTT

If you do not use auto-discovery in Home Assistant, follow these steps to manually create entities in your `configuration.yaml`. 

```yaml
mqtt:
  sensor:
    - name: "Battery voltage"
      state_topic: "rngsync/state"
      unit_of_measurement: "V"
      device_class: "voltage"
      value_template: "{{ value_json.battery_voltage }}"
    - name: "Battery SOC"
      state_topic: "rngsync/state"
      unit_of_measurement: "%"
      device_class: "battery"
      value_template: "{{ value_json.battery_percentage }}"
    - name: "Solar power"
      state_topic: "rngsync/state"
      unit_of_measurement: "W"
      device_class: "power"
      value_template: "{{ value_json.pv_power }}"
    - name: "Solar current"
      state_topic: "rngsync/state"
      unit_of_measurement: "A"
      device_class: "current"
      value_template: "{{ value_json.pv_current }}"
    - name: "Power generation today"
      state_topic: "rngsync/state"
      unit_of_measurement: "Wh"
      device_class: "energy"
      value_template: "{{ value_json.power_generation_today }}"
    - name: "Temperature"
      state_topic: "rngsync/state"
      unit_of_measurement: "°F"
      device_class: "temperature"
      value_template: "{{ value_json.controller_temperature }}"
    - name: "Load switch"
      state_topic: "rngsync/load/state"
      command_topic: "rngsync/load/set"
      device_class: "switch"
    - name: "RNG SyNC - Restart"
      command_topic: "rngsync/restart"
      device_class: "restart"
```

There are more fields like `charging_status`, `pv_voltage`, `power_consumption_today`, `battery_current`, `load_current`, `load_power`, `effective_current`  etc. Use [MQTT Explorer](http://mqtt-explorer.com/) to inspect the topic `rngsync` to know more about all the fields. Learn more about device classes [here](https://www.home-assistant.io/integrations/sensor). If you want to toggle Fahrenheit and Celsius, you can easily do that from the Home tab in the BLE app. 