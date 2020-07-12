# HC-SR501

https://esphome.io/cookbook/pir.html

![](https://i.imgur.com/QBUQXQu.jpg)



```yaml
binary_sensor:
  - platform: gpio
    pin: <PIN_PIR_SENSOR_IS_CONNECTED_TO>
    name: "PIR Sensor"
    device_class: motion
```


References
* https://voltiq.ru/arduino-and-sensor-hc-sr501/

