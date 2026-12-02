# WithTheme(Defines WithTheme component.)

Defines WithTheme Logic Component.

## Summary

### Interfaces

| Name | Description |
| --- | --- |
| [WithThemeOptions](arkts-arkui-withtheme-comp-withthemeoptions-i.md) | Sets the theme colors and dark/light mode for components within the **WithTheme** scope. |

### Types

| Name | Description |
| --- | --- |
| [CustomTheme](arkts-arkui-withtheme-comp-customtheme-t.md) | Customizes the color scheme of components within the **WithTheme** scope. The specific color items are configured through the **CustomColors** interface. |

## Examples

When setting the partial dark/light mode, you need to add the dark.json resource file for the dark/light mode to take effect.



Example of the dark.json file content:

```TypeScript
{
    "color": [
      {
        "name": "start_window_background",
        "value": "#000000"
      }
    ]
  }
```
