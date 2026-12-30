# EnabledState

```TypeScript
export enum EnabledState
```

输入法启用状态。

**起始版本：** 15

<!--Device-inputMethod-export enum EnabledState--><!--Device-inputMethod-export enum EnabledState-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## BASIC_MODE

```TypeScript
BASIC_MODE = 1
```

基础访问模式。<br> <br>使用场景：输入法已启用但处于基础访问模式，仅具备基础输入能力，不支持高级功能（如自定义通信）。

**起始版本：** 15

<!--Device-EnabledState-BASIC_MODE = 1--><!--Device-EnabledState-BASIC_MODE = 1-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## DISABLED

```TypeScript
DISABLED = 0
```

未启用。<br> <br>使用场景：输入法已被禁用，不能作为当前输入法使用。

**起始版本：** 15

<!--Device-EnabledState-DISABLED = 0--><!--Device-EnabledState-DISABLED = 0-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## FULL_EXPERIENCE_MODE

```TypeScript
FULL_EXPERIENCE_MODE = 2
```

完整访问模式。<br> <br>使用场景：输入法已启用且处于完整访问模式，支持所有功能（包括自定义通信、预上屏等）。

**起始版本：** 15

<!--Device-EnabledState-FULL_EXPERIENCE_MODE = 2--><!--Device-EnabledState-FULL_EXPERIENCE_MODE = 2-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework
