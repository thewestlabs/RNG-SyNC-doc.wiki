### Custom logging
You can upload the data to custom server using this feature. The POST data is sent as JSON in the following format
```json
{
    "charging_status": "mppt",
    "pv_voltage": 13.6,
    "pv_current": 3.4,
    "battery_voltage": 13.2,
    "battery_percentage": 98,
    "pv_power": 40,
    "power_generation_today": 780,
    "power_consumption_today": 124,
    "controller_temperature": 67,
    "battery_current": 1.2
}
```
#### Authentication header
This value is sent as header `Authorization: Bearer <auth-header>`