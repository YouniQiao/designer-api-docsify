# ArkUI_NativeGestureAPI_1

```c
typedef struct ArkUI_NativeGestureAPI_1 {...} ArkUI_NativeGestureAPI_1
```

## 概述

提供创建敲击、长按、滑动、捏合、旋转、快滑手势及手势组的接口，并支持绑定手势、移除手势、设置手势打断回调和并行内部手势回调，用于配置和管理组件的触控交互识别与事件处理。<br>使用该模块配置手势时，推荐按以下流程操作： 调用[createTapGesture()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#createtapgesture)等接口创建手势识别器，调用[setGestureEventTarget()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setgestureeventtarget)注册手势事件回调，再调用[addGestureToNode()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#addgesturetonode) 将手势识别器绑定至组件节点；不再使用该手势时，调用[dispose()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#dispose)释放手势资源，如需先解除节点绑定，可在调用dispose()前调用[removeGestureFromNode()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#removegesturefromnode)。对于手势竞争场景， 可通过手势优先级、屏蔽模式或[setGestureInterrupterToNode()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setgestureinterruptertonode)配置响应策略；对于组件内部手势与外部自定义手势需要并行识别的场景，可调用 [setInnerGestureParallelTo()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#setinnergestureparallelto)设置并行内部手势事件回调。

<!--Device-typedef struct ArkUI_NativeGestureAPI_1 {...} ArkUI_NativeGestureAPI_1--><!--Device-typedef struct ArkUI_NativeGestureAPI_1 {...} ArkUI_NativeGestureAPI_1-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-arkui-nativemodule.md)

**所在头文件：** [native_gesture.h](capi-native-gesture-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int32_t version | 结构版本号 = 1。<br><!--Device-int32_t version--><!--Device-int32_t version-End--> |


### 成员函数

| 名称 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer\* (\*createTapGesture)(int32_t countNum, int32_t fingersNum)](#createtapgesture) | 创建敲击手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createLongPressGesture)(int32_t fingersNum, bool repeatResult, int32_t durationNum)](#createlongpressgesture) | 创建长按手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createPanGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double distanceNum)](#createpangesture) | 创建滑动手势。与[createSwipeGesture()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#createswipegesture)（快滑手势）不同，滑动手势基于最小拖动距离触发，快滑手势基于最小滑动速度触发。 创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。 如需先解除节点绑定，可在dispose()前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createPinchGesture)(int32_t fingersNum, double distanceNum)](#createpinchgesture) | 创建捏合手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createRotationGesture)(int32_t fingersNum, double angleNum)](#createrotationgesture) | 创建旋转手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createSwipeGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double speedNum)](#createswipegesture) | 创建快滑手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。 |
| [ArkUI_GestureRecognizer\* (\*createGroupGesture)(ArkUI_GroupGestureMode gestureMode)](#creategroupgesture) | 创建手势组。创建成功后，可调用addChildGesture()向该手势组添加子手势，再通过addGestureToNode()将手势组绑定到节点；不再使用时可按需调用removeChildGesture() 移除子手势，并调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose()前调用removeGestureFromNode()。 |
| [void (\*dispose)(ArkUI_GestureRecognizer\* recognizer)](#dispose) | 销毁通过createTapGesture()、createLongPressGesture()、createPanGesture()、createPinchGesture()、 createRotationGesture()、createSwipeGesture()、createGroupGesture()或createTapGestureWithDistanceThreshold()创建的手势， 释放资源。若手势已通过addGestureToNode()添加到节点，建议先调用removeGestureFromNode()解除节点绑定后再调用dispose()；调用dispose()后不得继续使用该手势指针。 |
| [int32_t (\*addChildGesture)(ArkUI_GestureRecognizer\* group, ArkUI_GestureRecognizer\* child)](#addchildgesture) | 向通过createGroupGesture()创建的手势组中增加子手势。需要先创建手势组和子手势，再调用addChildGesture()建立关联； 添加后，子手势将参与该手势组的识别流程。不再需要该子手势参与手势组识别时，可调用removeChildGesture()解除关联。 |
| [int32_t (\*removeChildGesture)(ArkUI_GestureRecognizer\* group, ArkUI_GestureRecognizer\* child)](#removechildgesture) | 从手势组中删除已通过addChildGesture()添加的子手势。调用后，该子手势不再作为该手势组的子手势参与手势组识别。 |
| [int32_t (\*setGestureEventTarget)(ArkUI_GestureRecognizer\* recognizer, ArkUI_GestureEventActionTypeMask actionTypeMask, void\* extraParams,void (\*targetReceiver)(ArkUI_GestureEvent\* event, void\* extraParams))](#setgestureeventtarget) | 设置手势关联回调，用于需要监听手势触发、更新或结束等事件并执行业务处理的场景。 需要先通过createTapGesture()、createLongPressGesture()等接口创建手势识别器，再调用setGestureEventTarget()设置事件回调， 然后通过addGestureToNode()将手势绑定到节点。建议在addGestureToNode()之前调用setGestureEventTarget()，以确保手势绑定到节点后即可响应事件。 |
| [int32_t (\*addGestureToNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer\* recognizer, ArkUI_GesturePriority mode,ArkUI_GestureMask mask)](#addgesturetonode) | 将通过createTapGesture()、createLongPressGesture()等接口创建的手势添加到UI组件。 应先创建手势识别器，再调用addGestureToNode()绑定到节点；不再需要节点响应该手势时，调用removeGestureFromNode()解除绑定，释放资源时再调用dispose()。 |
| [int32_t (\*removeGestureFromNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer\* recognizer)](#removegesturefromnode) | 从节点中移除已通过addGestureToNode()添加的手势。调用后，该节点不再响应该手势； 如需释放该手势资源，建议先调用removeGestureFromNode()解除节点绑定，再调用dispose()。 |
| [int32_t (\*setGestureInterrupterToNode)(ArkUI_NodeHandle node, ArkUI_GestureInterruptResult (\*interrupter)(ArkUI_GestureInterruptInfo\* info))](#setgestureinterruptertonode) | 设置节点手势打断回调，用于需要根据业务条件决定手势是否继续识别的场景，例如处理父子节点手势冲突或动态控制手势响应时使用。 该打断回调作用于通过addGestureToNode()添加到节点的手势及组件内置手势，在手势识别过程中会触发打断回调，开发者可根据业务条件决定手势是否继续识别。 |
| [ArkUI_GestureRecognizerType (\*getGestureType)(ArkUI_GestureRecognizer\* recognizer)](#getgesturetype) | 获取手势类别。 |
| [int32_t (\*setInnerGestureParallelTo)(ArkUI_NodeHandle node, void\* userData, ArkUI_GestureRecognizer\* (\*parallelInnerGesture)(ArkUI_ParallelInnerGestureEvent\* event))](#setinnergestureparallelto) | 设置并行内部手势事件回调，用于需要让组件内部手势与外部自定义手势并行识别的场景。 需要先通过createPanGesture()等接口创建自定义手势识别器，再通过addGestureToNode()将手势绑定到节点，然后调用setInnerGestureParallelTo()设置并行内部手势事件回调。 回调函数parallelInnerGesture返回的手势识别器应为通过create系列方法创建的自定义手势识别器，用于与组件内部手势并行识别。 <br>**说明：** 仅当节点绑定的手势中有滑动手势（createPanGesture）时才会触发该回调，若节点未绑定滑动手势，则该回调不会被触发。 |
| [ArkUI_GestureRecognizer\* (\*createTapGestureWithDistanceThreshold)(int32_t countNum, int32_t fingersNum, double distanceThreshold)](#createtapgesturewithdistancethreshold) | 创建带移动范围限制的敲击手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点； 不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定， 可在dispose()前调用removeGestureFromNode()。 |

## 成员函数说明

### createTapGesture()

```c
ArkUI_GestureRecognizer* (*createTapGesture)(int32_t countNum, int32_t fingersNum)
```

**描述：**

创建敲击手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createTapGesture)(int32_t countNum, int32_t fingersNum)--><!--Device-ArkUI_GestureRecognizer* (*createTapGesture)(int32_t countNum, int32_t fingersNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t countNum | 识别的连续点击次数，取值范围为大于0的整数。当设置的值小于1时，会被转化为默认值1。 |
| int32_t fingersNum | 触发点击的手指数，最小为1指，最大为10指。当设置小于1的值时，按照最小值1处理；当设置大于10的值时，按照最大值10处理。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的敲击手势指针，可用于后续绑定节点、注册回调或管理敲击手势识别。 |

### createLongPressGesture()

```c
ArkUI_GestureRecognizer* (*createLongPressGesture)(int32_t fingersNum, bool repeatResult, int32_t durationNum)
```

**描述：**

创建长按手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createLongPressGesture)(int32_t fingersNum, bool repeatResult, int32_t durationNum)--><!--Device-ArkUI_GestureRecognizer* (*createLongPressGesture)(int32_t fingersNum, bool repeatResult, int32_t durationNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fingersNum | 触发长按的最少手指数，最小为1指，最大取值为10指。超出取值范围时按照默认值1处理。 |
| bool repeatResult | 是否连续触发事件回调。 <br>true：连续触发；false：不连续触发。 |
| int32_t durationNum | 触发长按的最短时间，单位为毫秒（ms），有效值大于0。当传入的值小于等于0时，按照默认值500ms处理。当组件默认支持可拖拽时，长按触发时间小于500ms时长按事件优先拖拽事件响应； 长按触发时间大于等于500ms时，拖拽事件优先长按事件响应。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的长按手势指针，可用于后续绑定节点、注册回调或管理长按手势识别。 |

### createPanGesture()

```c
ArkUI_GestureRecognizer* (*createPanGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double distanceNum)
```

**描述：**

创建滑动手势。与[createSwipeGesture()](capi-arkui-nativemodule-arkui-nativegestureapi-1.md#createswipegesture)（快滑手势）不同，滑动手势基于最小拖动距离触发，快滑手势基于最小滑动速度触发。 创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。 如需先解除节点绑定，可在dispose()前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createPanGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double distanceNum)--><!--Device-ArkUI_GestureRecognizer* (*createPanGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double distanceNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fingersNum | 用于指定触发滑动的最少手指数，最小为1指，最大取值为10指。超出取值范围时按照默认值1处理。 |
| ArkUI_GestureDirectionMask directions | 用于指定触发滑动的手势方向，此枚举值支持逻辑与(&)和逻辑或（\|）运算。可根据业务需要选择方向：GESTURE_DIRECTION_HORIZONTAL适用于只识别水平滑动的场景， GESTURE_DIRECTION_VERTICAL适用于只识别垂直滑动的场景，GESTURE_DIRECTION_LEFT/RIGHT/UP/DOWN适用于只识别单一方向滑动的场景， GESTURE_DIRECTION_ALL适用于任意方向均可触发的场景，GESTURE_DIRECTION_NONE表示任何方向都不触发手势事件。 |
| double distanceNum | 用于指定触发滑动手势事件的最小拖动距离，取值范围(0, +∞)，单位为px。当设定的值小于等于0时，按默认值5px处理。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的滑动手势指针，可用于后续绑定节点、注册回调或管理滑动手势识别。 |

### createPinchGesture()

```c
ArkUI_GestureRecognizer* (*createPinchGesture)(int32_t fingersNum, double distanceNum)
```

**描述：**

创建捏合手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createPinchGesture)(int32_t fingersNum, double distanceNum)--><!--Device-ArkUI_GestureRecognizer* (*createPinchGesture)(int32_t fingersNum, double distanceNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fingersNum | 触发捏合的最少手指数，最小为2指，最大为5指。超出取值范围时按照默认值2处理。 |
| double distanceNum | 最小识别距离，取值范围(0, +∞)，单位为px。当设置识别距离的值小于等于0时，会被转化为默认值5px处理。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的捏合手势指针，可用于后续绑定节点、注册回调或管理捏合手势识别。 |

### createRotationGesture()

```c
ArkUI_GestureRecognizer* (*createRotationGesture)(int32_t fingersNum, double angleNum)
```

**描述：**

创建旋转手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createRotationGesture)(int32_t fingersNum, double angleNum)--><!--Device-ArkUI_GestureRecognizer* (*createRotationGesture)(int32_t fingersNum, double angleNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fingersNum | 触发旋转的最少手指数，最小为2指，最大为5指。超出取值范围时按照默认值2处理。 |
| double angleNum | 触发旋转手势的最小改变度数，取值范围(0, 360]，单位为deg。默认值：1deg。当传入的值小于等于0或大于360时，会被转化为默认值1。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的旋转手势指针，可用于后续绑定节点、注册回调或管理旋转手势识别。 |

### createSwipeGesture()

```c
ArkUI_GestureRecognizer* (*createSwipeGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double speedNum)
```

**描述：**

创建快滑手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点；不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose() 前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createSwipeGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double speedNum)--><!--Device-ArkUI_GestureRecognizer* (*createSwipeGesture)(int32_t fingersNum, ArkUI_GestureDirectionMask directions, double speedNum)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t fingersNum | 触发滑动的最少手指数，最小为1指，最大为10指。超出取值范围时，按照默认值1处理。 |
| ArkUI_GestureDirectionMask directions | 触发快滑手势的滑动方向。可根据需要识别的快滑方向选择：GESTURE_DIRECTION_HORIZONTAL适用于水平快滑场景， GESTURE_DIRECTION_VERTICAL适用于垂直快滑场景，GESTURE_DIRECTION_LEFT/RIGHT/UP/DOWN适用于只识别指定单一方向快滑的场景， GESTURE_DIRECTION_ALL适用于任意方向快滑均可触发的场景，GESTURE_DIRECTION_NONE表示任何方向都不触发手势事件。 |
| double speedNum | 识别滑动的最小速度，取值范围(0, +∞)，单位px/s。当设置滑动速度的值小于等于0时，会被转化为默认值100px/s。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的快滑手势指针，可用于后续绑定节点、注册回调或管理快滑手势识别。 |

### createGroupGesture()

```c
ArkUI_GestureRecognizer* (*createGroupGesture)(ArkUI_GroupGestureMode gestureMode)
```

**描述：**

创建手势组。创建成功后，可调用addChildGesture()向该手势组添加子手势，再通过addGestureToNode()将手势组绑定到节点；不再使用时可按需调用removeChildGesture() 移除子手势，并调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定，可在dispose()前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createGroupGesture)(ArkUI_GroupGestureMode gestureMode)--><!--Device-ArkUI_GestureRecognizer* (*createGroupGesture)(ArkUI_GroupGestureMode gestureMode)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GroupGestureMode](capi-native-gesture-h.md#arkui_groupgesturemode) gestureMode | 手势组模式。SEQUENTIAL_GROUP适用于需要按注册顺序依次识别多个手势的场景；PARALLEL_GROUP适用于多个手势需要同时识别且互不影响的场景； EXCLUSIVE_GROUP适用于多个手势同时竞争、任一手势识别成功后结束其他识别的互斥场景。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的手势组指针，可用于后续添加、移除或组合管理子手势。 |

### dispose()

```c
void (*dispose)(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

销毁通过createTapGesture()、createLongPressGesture()、createPanGesture()、createPinchGesture()、 createRotationGesture()、createSwipeGesture()、createGroupGesture()或createTapGestureWithDistanceThreshold()创建的手势， 释放资源。若手势已通过addGestureToNode()添加到节点，建议先调用removeGestureFromNode()解除节点绑定后再调用dispose()；调用dispose()后不得继续使用该手势指针。

<!--Device-void (*dispose)(ArkUI_GestureRecognizer* recognizer)--><!--Device-void (*dispose)(ArkUI_GestureRecognizer* recognizer)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 需要销毁的手势的指针。 |

### addChildGesture()

```c
int32_t (*addChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)
```

**描述：**

向通过createGroupGesture()创建的手势组中增加子手势。需要先创建手势组和子手势，再调用addChildGesture()建立关联； 添加后，子手势将参与该手势组的识别流程。不再需要该子手势参与手势组识别时，可调用removeChildGesture()解除关联。

<!--Device-int32_t (*addChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)--><!--Device-int32_t (*addChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* group | 需要被关联子手势的手势组。 |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* child | 需要添加到手势组中的子手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。比如添加手势到非手势组对象内。 |

### removeChildGesture()

```c
int32_t (*removeChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)
```

**描述：**

从手势组中删除已通过addChildGesture()添加的子手势。调用后，该子手势不再作为该手势组的子手势参与手势组识别。

<!--Device-int32_t (*removeChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)--><!--Device-int32_t (*removeChildGesture)(ArkUI_GestureRecognizer* group, ArkUI_GestureRecognizer* child)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* group | 需要被删除子手势的手势组。 |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* child | 需要从手势组中删除的子手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### setGestureEventTarget()

```c
int32_t (*setGestureEventTarget)(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventActionTypeMask actionTypeMask, void* extraParams,void (*targetReceiver)(ArkUI_GestureEvent* event, void* extraParams))
```

**描述：**

设置手势关联回调，用于需要监听手势触发、更新或结束等事件并执行业务处理的场景。 需要先通过createTapGesture()、createLongPressGesture()等接口创建手势识别器，再调用setGestureEventTarget()设置事件回调， 然后通过addGestureToNode()将手势绑定到节点。建议在addGestureToNode()之前调用setGestureEventTarget()，以确保手势绑定到节点后即可响应事件。

<!--Device-int32_t (*setGestureEventTarget)(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventActionTypeMask actionTypeMask, void* extraParams, void (*targetReceiver)(ArkUI_GestureEvent* event, void* extraParams))--><!--Device-int32_t (*setGestureEventTarget)(ArkUI_GestureRecognizer* recognizer, ArkUI_GestureEventActionTypeMask actionTypeMask, void* extraParams, void (*targetReceiver)(ArkUI_GestureEvent* event, void* extraParams))-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 需要被绑定回调事件的各类手势指针。 |
| ArkUI_GestureEventActionTypeMask actionTypeMask | 需要响应的手势事件类型集合，一次性可以注册多个事件类型，在回调中区分回调事件类型。 例：actionTypeMask = GESTURE_EVENT_ACTION_ACCEPT \| GESTURE_EVENT_ACTION_UPDATE; |
| void\* extraParams | targetReceiver回调时传入的上下文数据，当需要在回调中访问自定义业务数据时传入对应数据指针。 |
| void (\*targetReceiver)(ArkUI_GestureEvent\* event, void\* extraParams) | 手势事件回调函数，用于处理已注册手势类型的事件。其中event为手势回调数据，extraParams为注册时传入的上下文数据，无返回值。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### addGestureToNode()

```c
int32_t (*addGestureToNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer, ArkUI_GesturePriority mode,ArkUI_GestureMask mask)
```

**描述：**

将通过createTapGesture()、createLongPressGesture()等接口创建的手势添加到UI组件。 应先创建手势识别器，再调用addGestureToNode()绑定到节点；不再需要节点响应该手势时，调用removeGestureFromNode()解除绑定，释放资源时再调用dispose()。

<!--Device-int32_t (*addGestureToNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer, ArkUI_GesturePriority mode, ArkUI_GestureMask mask)--><!--Device-int32_t (*addGestureToNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer, ArkUI_GesturePriority mode, ArkUI_GestureMask mask)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 需要被绑定手势的ArkUI组件节点指针。 |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 绑定此节点的手势识别器。 |
| [ArkUI_GesturePriority](capi-native-gesture-h.md#arkui_gesturepriority) mode | 手势优先级模式，用于设置该手势添加到节点后的响应优先级和与其他手势的竞争关系。 |
| [ArkUI_GestureMask](capi-native-gesture-h.md#arkui_gesturemask) mask | 手势屏蔽模式，用于控制该手势添加到节点后与其他手势之间的屏蔽或透传关系。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### removeGestureFromNode()

```c
int32_t (*removeGestureFromNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer)
```

**描述：**

从节点中移除已通过addGestureToNode()添加的手势。调用后，该节点不再响应该手势； 如需释放该手势资源，建议先调用removeGestureFromNode()解除节点绑定，再调用dispose()。

<!--Device-int32_t (*removeGestureFromNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer)--><!--Device-int32_t (*removeGestureFromNode)(ArkUI_NodeHandle node, ArkUI_GestureRecognizer* recognizer)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 需要被移除手势的节点指针。 |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 需要被移除的手势识别器。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### setGestureInterrupterToNode()

```c
int32_t (*setGestureInterrupterToNode)(ArkUI_NodeHandle node, ArkUI_GestureInterruptResult (*interrupter)(ArkUI_GestureInterruptInfo* info))
```

**描述：**

设置节点手势打断回调，用于需要根据业务条件决定手势是否继续识别的场景，例如处理父子节点手势冲突或动态控制手势响应时使用。 该打断回调作用于通过addGestureToNode()添加到节点的手势及组件内置手势，在手势识别过程中会触发打断回调，开发者可根据业务条件决定手势是否继续识别。

<!--Device-int32_t (*setGestureInterrupterToNode)(ArkUI_NodeHandle node, ArkUI_GestureInterruptResult (*interrupter)(ArkUI_GestureInterruptInfo* info))--><!--Device-int32_t (*setGestureInterrupterToNode)(ArkUI_NodeHandle node, ArkUI_GestureInterruptResult (*interrupter)(ArkUI_GestureInterruptInfo* info))-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 需要被设置手势打断回调的ArkUI节点指针。 |
| ArkUI_GestureInterruptResult (\*interrupter)(ArkUI_GestureInterruptInfo\* info) | 打断回调，info返回手势打断数据。interrupter返回GESTURE_INTERRUPT_RESULT_CONTINUE，手势正常进行； 返回GESTURE_INTERRUPT_RESULT_REJECT，手势打断。设置此参数为nullptr时将取消注册回调函数。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### getGestureType()

```c
ArkUI_GestureRecognizerType (*getGestureType)(ArkUI_GestureRecognizer* recognizer)
```

**描述：**

获取手势类别。

<!--Device-ArkUI_GestureRecognizerType (*getGestureType)(ArkUI_GestureRecognizer* recognizer)--><!--Device-ArkUI_GestureRecognizerType (*getGestureType)(ArkUI_GestureRecognizer* recognizer)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [ArkUI_GestureRecognizer](capi-arkui-nativemodule-arkui-gesturerecognizer.md)\* recognizer | 手势指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizerType](capi-native-gesture-h.md#arkui_gesturerecognizertype) | 返回手势识别器的手势类型。 |

### setInnerGestureParallelTo()

```c
int32_t (*setInnerGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelInnerGesture)(ArkUI_ParallelInnerGestureEvent* event))
```

**描述：**

设置并行内部手势事件回调，用于需要让组件内部手势与外部自定义手势并行识别的场景。 需要先通过createPanGesture()等接口创建自定义手势识别器，再通过addGestureToNode()将手势绑定到节点，然后调用setInnerGestureParallelTo()设置并行内部手势事件回调。 回调函数parallelInnerGesture返回的手势识别器应为通过create系列方法创建的自定义手势识别器，用于与组件内部手势并行识别。 <br>**说明：** 仅当节点绑定的手势中有滑动手势（createPanGesture）时才会触发该回调，若节点未绑定滑动手势，则该回调不会被触发。

<!--Device-int32_t (*setInnerGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelInnerGesture)(ArkUI_ParallelInnerGestureEvent* event))--><!--Device-int32_t (*setInnerGestureParallelTo)(ArkUI_NodeHandle node, void* userData, ArkUI_GestureRecognizer* (*parallelInnerGesture)(ArkUI_ParallelInnerGestureEvent* event))-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| ArkUI_NodeHandle node | 需要被设置并行内部手势事件回调的ArkUI节点指针。 |
| void\* userData | 用户自定义数据，设置后会作为并行内部手势事件回调的上下文数据透传，供开发者在处理回调时使用。当不需要传递额外上下文时可传入nullptr。 |
| ArkUI_GestureRecognizer\* (\*parallelInnerGesture)(ArkUI_ParallelInnerGestureEvent\* event) | 并行内部手势事件回调函数，用于根据并行内部手势事件数据返回需要与内部手势并行识别的手势识别器指针。 其中event为并行内部手势事件数据，返回值为需要并行的手势识别器指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 错误码。<br>[ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) 成功。<br>[ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) 参数错误。 |

### createTapGestureWithDistanceThreshold()

```c
ArkUI_GestureRecognizer* (*createTapGestureWithDistanceThreshold)(int32_t countNum, int32_t fingersNum, double distanceThreshold)
```

**描述：**

创建带移动范围限制的敲击手势。创建成功后返回的手势识别器可通过addGestureToNode()添加到节点； 不再使用时，调用dispose()释放资源，释放后不得继续使用该手势识别器。如需先解除节点绑定， 可在dispose()前调用removeGestureFromNode()。

<!--Device-ArkUI_GestureRecognizer* (*createTapGestureWithDistanceThreshold)(int32_t countNum, int32_t fingersNum, double distanceThreshold)--><!--Device-ArkUI_GestureRecognizer* (*createTapGestureWithDistanceThreshold)(int32_t countNum, int32_t fingersNum, double distanceThreshold)-End-->

**参数：**

| 参数项 | 描述 |
| -- | -- |
| int32_t countNum | 识别的连续点击次数，取值范围为大于0的整数。当设置的值小于1时，会被转化为默认值1。 |
| int32_t fingersNum | 触发点击的手指数，最小为1指，最大为10指。当设置小于1的值时，按照最小值1处理；当设置大于10的值时，按照最大值10处理。 |
| double distanceThreshold | 手指允许的移动距离范围，取值范围(0, +∞)，单位为vp。当设置的值小于等于0时，会被转化为默认值无穷大。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [ArkUI_GestureRecognizer\*](capi-arkui-nativemodule-arkui-gesturerecognizer.md) | 返回创建的带移动范围限制的敲击手势指针，可用于后续绑定节点、注册回调或管理敲击手势识别。 |


