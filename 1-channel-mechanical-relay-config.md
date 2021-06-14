For a single-channel relay the config seems to be a bit different compared to the multi-channel relays. `mode` parameter has to be set to `OUTPUT_OPEN_DRAIN`

```yaml
switch:  
  - platform: gpio
    name: "Water Valve Switch"
    pin:
      number: GPIO21
      mode: OUTPUT_OPEN_DRAIN
      inverted: yes
```