# WithTheme(Defines WithTheme component.)

Defines WithTheme Logic Component.

## 汇总

### 接口

| 名称 | 说明 |
| --- | --- |
| [WithThemeOptions](arkts-arkui-withtheme-comp-withthemeoptions-i.md) | 设置WithTheme作用域内组件默认配色及深浅色模式。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [CustomTheme](arkts-arkui-withtheme-comp-customtheme-t.md) | 用于自定义WithTheme作用域内组件的配色方案，具体配色项通过CustomColors接口配置。 |

## 示例

设置局部深浅色模式时，需要添加dark.json资源文件，深浅色模式才会生效。



dark.json数据示例：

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
