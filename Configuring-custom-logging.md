### Custom logging

<img width="300" alt="Screenshot 2023-01-26 at 12 18 24 AM" src="https://user-images.githubusercontent.com/111796612/214788335-593b7ee5-5fc7-4e77-9ecb-1612014f7a49.png">

You can upload the data to your own server using this feature. The POST request body is sent as JSON in the following format:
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
This optional value is sent as HTTP header `Authorization: Bearer <auth-header>`

Example php code at the server:
```php
$headers = getallheaders();
if ($headers['Authorization'] != "Bearer 123456789") {
    header( 'HTTP/1.0 403 Forbidden', true, 403 );
    die('403 Forbidden');
}
$json_data = json_decode(file_get_contents('php://input'), true);
```

However, note that a microcontroller has limited resources to make ssl encrypted requests, so if the calls are failing, use http instead of https.

### Next

* [Configure PVOutput](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-PVOutput)
* [Configure MQTT](https://github.com/thewestlabs/RNG-SyNC-doc/wiki/Configuring-MQTT)