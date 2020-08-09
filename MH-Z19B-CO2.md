```yaml
  #-----------------------------------------------------------------------------
  # MH-Z19B CO2 Sensor History Every 10 minutes (20x 30 seconds)
  - platform: template
    name: "${upper_location} MH-Z19B CO2 History"
    unit_of_measurement: "ppm"
    icon: "mdi:molecule-co2"
    update_interval: 30s
    lambda: |-
      return id(co2_sensor).state;
    filters:
      - sliding_window_moving_average:
          window_size: 20
          send_every: 20
          send_first_at: 2
```