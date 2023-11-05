## Manualy deploying firmware to Pico W

  1. Connect Pico to your laptop while pressing BOOTSEL button and copy the firmware [uf2](https://micropython.org/download/rp2-pico-w/rp2-pico-w-latest.uf2) file to Pico.
  2. Download and install thonny editor ([thonny.org](https://thonny.org/)), enable View -> File
  3. Download and unzip the RNG-SyNC source code provided.
  4. Upload the entire code to your Pico W using Thonny editor (Do not press BOOTSEL now, [read more](https://www.electromaker.io/blog/article/electromaker-educator-getting-started-with-the-pico-w)).
<img width="700px" src="https://user-images.githubusercontent.com/111796612/202618561-c0973ac7-efcb-4c31-af6c-e20cfc7628ea.png" />

  5. Configure using Bluetooth app. 

## Manually configuring MQTT

If you do not use discovery in Home Assistant, follow these steps manually create entities in your `configuration.yaml`. 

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

There are more fields like `charging_status`, `pv_voltage`, `power_consumption_today`, `battery_current`, `load_current`, `load_power`, `effective_current`  etc. Learn more about device classes [here](https://www.home-assistant.io/integrations/sensor). If you want to toggle Fahrenheit and Celsius, you can easily do that from the Home tab in the BLE app. 