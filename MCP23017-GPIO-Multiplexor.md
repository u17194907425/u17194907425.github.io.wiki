Supply Voltage: 1.8v - 5.5v

**PDF**: [link](https://raw.githubusercontent.com/u17194907425/u17194907425.github.io/master/files/MCP23017pdf.pdf)

```yaml
i2c:
  sda: GPIO27
  scl: GPIO14
  scan: True
```

```yaml
# 16-channels multiplexor
mcp23017:
  - id: 'mcp23017_hub'
    address: 0x20
```

```yaml
#-------------------------------------------------------------------------------
switch:
  - platform: gpio
    name: "MCP23017 Pin #0"
    pin:
      mcp23017: mcp23017_hub
      number: 0
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #1"
    pin:
      mcp23017: mcp23017_hub
      number: 1
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #2"
    pin:
      mcp23017: mcp23017_hub
      number: 2
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #3"
    pin:
      mcp23017: mcp23017_hub
      number: 3
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #4"
    pin:
      mcp23017: mcp23017_hub
      number: 4
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #5"
    pin:
      mcp23017: mcp23017_hub
      number: 5
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #6"
    pin:
      mcp23017: mcp23017_hub
      number: 6
      mode: OUTPUT
      inverted: True
  
  - platform: gpio
    name: "MCP23017 Pin #7"
    pin:
      mcp23017: mcp23017_hub
      number: 7
      mode: OUTPUT
      inverted: True
```