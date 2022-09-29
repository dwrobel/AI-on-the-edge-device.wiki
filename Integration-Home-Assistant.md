## Integration into Home Assistant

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