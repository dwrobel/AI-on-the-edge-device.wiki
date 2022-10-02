# Integration into Home Assistant
There are 2 ways to get the data into your Home Assistant:
1. Using MQTT
2. Using REST calls

The first one is the easier way if you already have MQTT in use for other sensors.

## Using MQTT


## Using REST
When using REST, Home Assistant has to periodically call an URL on the ESP32 which in return provides JSON formated data:
`http://<IP>/json`
This would return:
```JSON
{
"main":
  {
    "value": "512.3020",
    "raw": "0512.3020",
    "error": "no error",
    "rate": 0.000000,
    "timestamp": "2022-10-02T20:32:06"
  }
}
```

Instead of getting JSON, you can also access plain values using the following URLs:
 - `http://<IP>/value.html?all=true&type=value`
 - `http://<IP>/value.html?all=true&type=raw`
 - `http://<IP>/value.html?all=true&type=error`
 - `http://<IP>/value.html?all=true&type=prevalue`


To do such a REST call, you need to create a REST sensor:
```yaml
sensor:
- platform: rest
  name: "Gasmeter JSON" 
  resource: http://<IP>/json
  json_attributes:
    - main
  value_template: '{{ value_json.value }}'
  headers:
    Content-Type: application/json
  scan_interval: 60

template:
  sensor:
  - name: "Gasmeter Value from JSON"
    unique_id: gas_meter_value_from_json
    state: "{{ state_attr('sensor.gasmeter_json','main')['value'] }}"
    unit_of_measurement: 'm³'

```
See also https://community.home-assistant.io/t/rest-sensor-nested-json/243420/9


***


# old
To add Mqtt fields to Home Assistant you have to add those into your `configuration.yaml`. I use this project for electricity meter there for I put `unit_of_measurement` "kWh". Don't forget to update your Mqtt topic instead of mines `powermeter`. In the same way you can add others if you use multiple rows reading.

```yml
mqtt:
  sensor:
    - name: "Main meter AIOE"
      state_topic: "powermeter/main/value"
      value_template: "{{ value }}"
      unit_of_measurement: "kWh"
      icon: "mdi:flash"
    - name: "Main rate meter AIOE"
      state_topic: "powermeter/main/rate"
      value_template: "{{ value }}"
      icon: "mdi:swap-vertical"
    - name: "Main timestamp meter AIOE"
      state_topic: "powermeter/main/timestamp"
      value_template: "{{ value }}"
      icon: "mdi:clock-outline"
  binary_sensor:
    - name: "Main error meter AIOE"
      state_topic: "powermeter/main/error"
      value_template: "{%if value != 'no error' -%}ON{%-else-%}OFF{%-endif%}"
      json_attributes_topic: "powermeter/main/json"
      icon: "mdi:alert-circle"
```

### With REST

Without using mqtt you can set a sensor in hassio to read the value: 

```yml
- platform: rest
  resource: http://###IP###/wasserzaehler.html
  name: cold_water 
  unit_of_measurement: "l"
```