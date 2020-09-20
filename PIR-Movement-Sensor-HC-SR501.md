# HC-SR501

VCC = 4.5-20v

https://esphome.io/cookbook/pir.html

```yaml
binary_sensor:
  - platform: gpio
    pin: <PIN_PIR_SENSOR_IS_CONNECTED_TO>
    name: "PIR Sensor"
    device_class: motion
```

Faster drop "ON" state to "OFF" ~ 2 seconds
![Quicker](https://i.imgur.com/KA5xH27.png)

Lower sensitivity (claimed as lower distance)
![](https://i.imgur.com/c0jgu0Q.png)

![](https://i.imgur.com/QBUQXQu.jpg)





References
* https://voltiq.ru/arduino-and-sensor-hc-sr501/
* https://components101.com/hc-sr501-pir-sensor





***

![](https://i.imgur.com/0OQh2p2.png)