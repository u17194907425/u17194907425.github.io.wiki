```yaml
- type: state-icon
    entity: input_boolean.is_home_empty
    style:
      left: 30%
      top: 82%
      transform: scale(2)
      '--paper-item-icon-active-color': '#f628cf'
      '--paper-item-icon-color': green
    tap_action:
      action: toggle
```