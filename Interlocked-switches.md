https://esphome.io/components/switch/gpio.html#switch-gpio-interlocking

```yaml
switch:
  - id: motor1_1
    name: 'Мотор1 1'
    platform: gpio
    pin: GPIO32
    interlock: &interlock_motor_1 [motor1_1, motor1_2]
    
  - id: motor1_2
    name: 'Мотор1 2'
    platform: gpio
    pin: GPIO33
    interlock: *interlock_motor_1
```