# TapGesture

支持单击、双击和多次点击事件的识别，适用于为组件绑定点击交互、区分不同点击次数并触发对应业务逻辑的场景。

> **说明：** 
> 
> 从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> 
> 当组件同时绑定双击和单击手势且双击手势先绑定时，单击手势会有300ms的延时。

## TapGesture

```TypeScript
TapGesture(value?: TapGestureParameters)
```

创建点击手势对象。继承自[GestureInterface<T>](arkts-arkui-tapgesture-comp-gestureinterface-i.md)。

触发点击手势事件的设备类型为键盘或手柄时，事件的[SourceTool](arkts-arkui-common-comp-sourcetool-e.md)值为Unknown，事件的SourceType值为KEY或JOYSTICK。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TapGestureInterface-(value?: TapGestureParameters): TapGestureInterface--><!--Device-TapGestureInterface-(value?: TapGestureParameters): TapGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TapGestureParameters](arkts-arkui-tapgesture-comp-tapgestureparameters-i.md) | 否 | 点击手势的相关参数。 |

## TapGesture

```TypeScript
TapGesture(event: (event: GestureEvent) => void)
```

点击手势识别成功回调。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-TapGestureInterface-onAction(event: (event: GestureEvent) => void): TapGestureInterface--><!--Device-TapGestureInterface-onAction(event: (event: GestureEvent) => void): TapGestureInterface-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: GestureEvent) =&gt; void | 是 | 手势事件回调函数。 |

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [EventTargetInfo](arkts-arkui-tapgesture-comp-eventtargetinfo-c.md) | 手势识别器对应组件的信息。 |
| [GestureGroupHandler](arkts-arkui-tapgesture-comp-gesturegrouphandler-c.md) | 手势组处理器对象类型，用于将多个手势组合后统一绑定到组件，适用于需要协调单击、双击、长按等多种手势识别顺序或并发关系的场景。 |
| [GestureHandler](arkts-arkui-tapgesture-comp-gesturehandler-c.md) | 手势处理器的基础类型，用于承载具体手势处理器的通用配置能力，例如设置手势标志和限定支持的事件输入源。 |
| [GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md) | 手势识别器对象，支持查询手势标志、类型、状态、目标组件信息，控制识别器使能状态、阻止当前识别过程并判断绑定节点是否属于指定组件子树，适用于手势识别状态管理和手势竞争处理场景。 |
| [LongPressGestureHandler](arkts-arkui-tapgesture-comp-longpressgesturehandler-c.md) | 长按手势处理器对象类型，用于识别组件上的长按交互，适用于需要按住后触发操作的场景，并支持配置触发手指数、长按时长、是否连续触发及移动阈值等识别条件。 |
| [LongPressRecognizer](arkts-arkui-tapgesture-comp-longpressrecognizer-c.md) | 长按手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询长按是否重复触发、触发时长阈值和可识别最大移动距离，适用于长按手势识别配置查询场景。 |
| [PanGestureHandler](arkts-arkui-tapgesture-comp-pangesturehandler-c.md) | 滑动手势处理器对象类型，用于识别组件上的拖动或滑动交互，适用于需要跟随手指移动更新状态的场景，并支持配置触发手指数、滑动方向、最小拖动距离及不同输入源的触发距离。 |
| [PanGestureOptions](arkts-arkui-tapgesture-comp-pangestureoptions-c.md) | 定义PanGesture配置参数选项。 |
| [PanRecognizer](arkts-arkui-tapgesture-comp-panrecognizer-c.md) | 滑动手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询滑动手势属性、识别方向、最小滑动距离以及不同输入源的滑动阈值，适用于滑动手势识别配置查询场景。 |
| [PinchGestureHandler](arkts-arkui-tapgesture-comp-pinchgesturehandler-c.md) | 捏合手势处理器对象类型，用于识别组件上的多指捏合交互，适用于缩放类操作场景，并支持配置触发手指数、最小识别距离及手指数限制等识别条件。 |
| [PinchRecognizer](arkts-arkui-tapgesture-comp-pinchrecognizer-c.md) | 捏合手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询捏合手势的最小识别距离阈值，适用于缩放类手势识别配置查询场景。 |
| [RotationGestureHandler](arkts-arkui-tapgesture-comp-rotationgesturehandler-c.md) | 旋转手势处理器对象类型，用于识别组件上的多指旋转交互，适用于需要旋转对象或调整角度的场景，并支持配置触发手指数、最小改变角度及手指数限制等识别条件。 |
| [RotationRecognizer](arkts-arkui-tapgesture-comp-rotationrecognizer-c.md) | 旋转手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询触发旋转手势的最小角度阈值，适用于旋转交互的手势识别配置查询场景。 |
| [ScrollableTargetInfo](arkts-arkui-tapgesture-comp-scrollabletargetinfo-c.md) | 手势识别器对应的滚动类容器组件的信息，继承于[EventTargetInfo](arkts-arkui-tapgesture-comp-eventtargetinfo-c.md)。 |
| [SwipeGestureHandler](arkts-arkui-tapgesture-comp-swipegesturehandler-c.md) | 快滑手势处理器对象类型，用于识别组件上的快速滑动交互，适用于需要根据滑动方向或速度触发操作的场景，并支持配置触发手指数、滑动方向和最小速度。 |
| [SwipeRecognizer](arkts-arkui-tapgesture-comp-swiperecognizer-c.md) | 快滑手势识别器对象，继承于[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持查询快滑手势的速度阈值和滑动方向，适用于快滑手势识别配置查询场景。 |
| [TapGestureHandler](arkts-arkui-tapgesture-comp-tapgesturehandler-c.md) | 点击手势处理器对象类型，用于识别组件上的点击交互，适用于单击、多击或多指点击等触控场景，并支持配置点击次数、触发手指数等识别条件。 |
| [TapRecognizer](arkts-arkui-tapgesture-comp-taprecognizer-c.md) | 点击手势识别器对象，继承自[GestureRecognizer](arkts-arkui-tapgesture-comp-gesturerecognizer-c.md)，支持获取点击次数阈值，适用于查询单击或多次点击手势的识别配置。 |
| [TouchRecognizer](arkts-arkui-tapgesture-comp-touchrecognizer-c.md) | 触摸识别器对象，支持获取触摸目标信息、取消当前触摸交互以及判断绑定节点是否属于指定组件子树，适用于触摸处理和事件分发控制场景。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md) | 基础手势事件类型。继承自[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md) | 基础手势处理器配置参数。 |
| [EventLocationInfo](arkts-arkui-tapgesture-comp-eventlocationinfo-i.md) | 用于点击手势获取点击位置坐标。 |
| [FingerInfo](arkts-arkui-tapgesture-comp-fingerinfo-i.md) | 手指信息类型。 |
| [GestureEvent](arkts-arkui-tapgesture-comp-gestureevent-i.md) | 定义手势的事件信息。继承自[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [GestureGroupGestureHandlerOptions](arkts-arkui-tapgesture-comp-gesturegroupgesturehandleroptions-i.md) | 手势组处理器配置参数。 |
| [GestureGroupInterface](arkts-arkui-tapgesture-comp-gesturegroupinterface-i.md) | 手势识别组合，即两种及以上手势组合为复合手势，支持顺序识别、并发识别和互斥识别。 |
| [GestureInfo](arkts-arkui-tapgesture-comp-gestureinfo-i.md) | 手势信息类型。 |
| [GestureInterface](arkts-arkui-tapgesture-comp-gestureinterface-i.md) | Gesture接口用于配置手势的公共属性，支持设置手势标志和手势响应的输入类型。 |
| [LongPressGestureEvent](arkts-arkui-tapgesture-comp-longpressgestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [LongPressGestureHandlerOptions](arkts-arkui-tapgesture-comp-longpressgesturehandleroptions-i.md) | 长按手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [LongPressGestureInterface](arkts-arkui-tapgesture-comp-longpressgestureinterface-i.md) | 用于触发长按手势事件，触发长按手势的最少手指数为1，默认最短长按时间为500毫秒。可配置duration参数控制最短长按时长。 |
| [PanGestureEvent](arkts-arkui-tapgesture-comp-pangestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [PanGestureHandlerOptions](arkts-arkui-tapgesture-comp-pangesturehandleroptions-i.md) | 滑动手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [PanGestureInterface](arkts-arkui-tapgesture-comp-pangestureinterface-i.md) | 滑动手势事件，当滑动的最小距离达到设定的最小值时触发滑动手势事件。 |
| [PinchGestureEvent](arkts-arkui-tapgesture-comp-pinchgestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [PinchGestureHandlerOptions](arkts-arkui-tapgesture-comp-pinchgesturehandleroptions-i.md) | 捏合手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [PinchGestureInterface](arkts-arkui-tapgesture-comp-pinchgestureinterface-i.md) | 用于触发捏合手势，最少需要2指，最多5指，最小识别距离为5vp。在支持鼠标和键盘输入的设备上，通过“Ctrl+鼠标滚轮”也可以触发捏合手势。 |
| [RotationGestureEvent](arkts-arkui-tapgesture-comp-rotationgestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [RotationGestureHandlerOptions](arkts-arkui-tapgesture-comp-rotationgesturehandleroptions-i.md) | 旋转手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [RotationGestureInterface](arkts-arkui-tapgesture-comp-rotationgestureinterface-i.md) | 用于触发旋转手势，最少需要2指，最多5指，最小改变度数为1度。该手势不支持通过触控板双指旋转操作触发。 |
| [SwipeGestureEvent](arkts-arkui-tapgesture-comp-swipegestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [SwipeGestureHandlerOptions](arkts-arkui-tapgesture-comp-swipegesturehandleroptions-i.md) | 快滑手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [SwipeGestureInterface](arkts-arkui-tapgesture-comp-swipegestureinterface-i.md) | 用于触发快滑手势，滑动速度需大于速度阈值，默认最小速度为100vp/s。 |
| [TapGestureEvent](arkts-arkui-tapgesture-comp-tapgestureevent-i.md) | 继承自[BaseGestureEvent](arkts-arkui-tapgesture-comp-basegestureevent-i.md)。可将该对象作为[onGestureJudgeBegin](arkts-arkui-common-comp-commonmethod-c.md#ongesturejudgebegin)的event参数来传递。 |
| [TapGestureHandlerOptions](arkts-arkui-tapgesture-comp-tapgesturehandleroptions-i.md) | 点击手势处理器配置参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |
| [TapGestureParameters](arkts-arkui-tapgesture-comp-tapgestureparameters-i.md) | 点击手势参数。继承自[BaseHandlerOptions](arkts-arkui-tapgesture-comp-basehandleroptions-i.md)。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [GestureType](arkts-arkui-tapgesture-comp-gesturetype-t.md) | 定义手势类型。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [GestureJudgeResult](arkts-arkui-tapgesture-comp-gesturejudgeresult-e.md) | 定义手势竞争结果。 |
| [GestureMask](arkts-arkui-tapgesture-comp-gesturemask-e.md) | 定义是否屏蔽子组件手势。 |
| [GestureMode](arkts-arkui-tapgesture-comp-gesturemode-e.md) | 定义手势组的识别模式。 |
| [GesturePriority](arkts-arkui-tapgesture-comp-gesturepriority-e.md) | 绑定手势的优先级，适用于多个手势同时绑定时需要控制手势响应先后或处理手势冲突的场景。 |
| [GestureRecognizerState](arkts-arkui-tapgesture-comp-gesturerecognizerstate-e.md) | 定义手势识别器状态。 |
| [PanDirection](arkts-arkui-tapgesture-comp-pandirection-e.md) | 与SwipeDirection不同，PanDirection没有角度限制。 |
| [SwipeDirection](arkts-arkui-tapgesture-comp-swipedirection-e.md) | 定义滑动手势的触发方向。 |

## 示例

该示例通过LongPressGesture实现了长按手势的识别。从API version 22开始，支持通过[LongPressGestureHandlerOptions](./ts-gesturehandler.md#longpressgesturehandleroptions)的allowableMovement属性设置识别手势的最大移动距离。

```TypeScript
// xxx.ets
@Entry
@Component
struct LongPressGestureExample {
  @State count: number = 0;

  build() {
    Column() {
      Text('LongPress onAction:' + this.count).fontSize(28)
        // 至少一指长按文本触发该手势事件。
        .gesture(
        // 设置长按手势识别器识别的手势的最大移动距离为200px。
        LongPressGesture({ repeat: true, allowableMovement: 200 })
          // 由于repeat设置为true，长按动作存在时会连续触发，触发间隔为duration（默认值500ms）。
          .onAction((event: GestureEvent) => {
            if (event && event.repeat) {
              this.count++;
            }
          })
            // 长按动作一结束触发。
          .onActionEnd(() => {
            this.count = 0;
          })
        )
    }
    .height(200)
    .width(300)
    .padding(20)
    .border({ width: 3 })
    .margin(30)
  }
}
```

该示例通过PanGesture实现了单指/双指滑动手势的识别。

```TypeScript
// xxx.ets
@Entry
@Component
struct PanGestureExample {
  @State offsetX: number = 0;
  @State offsetY: number = 0;
  @State positionX: number = 0;
  @State positionY: number = 0;
  private panOption: PanGestureOptions = new PanGestureOptions({ direction: PanDirection.Left | PanDirection.Right });

  build() {
    Column() {
      Column() {
        Text('PanGesture offset:\nX: ' + this.offsetX + '\n' + 'Y: ' + this.offsetY)
      }
      .height(200)
      .width(300)
      .padding(20)
      .border({ width: 3 })
      .margin(50)
      .translate({ x: this.offsetX, y: this.offsetY, z: 0 }) // 以组件左上角为坐标原点进行移动
      // 左右滑动触发该手势事件
      .gesture(
      PanGesture(this.panOption)
        .onActionStart((event: GestureEvent) => {
          console.info('Pan start');
          console.info(`Pan start timeStamp is: ${event.timestamp}`);
        })
        .onActionUpdate((event: GestureEvent) => {
          if (event) {
            // 根据滑动偏移量更新组件当前位置
            this.offsetX = this.positionX + event.offsetX;
            this.offsetY = this.positionY + event.offsetY;
          }
        })
        .onActionEnd((event: GestureEvent) => {
          // 滑动结束后保存当前位置，作为下一次滑动的起始位置
          this.positionX = this.offsetX;
          this.positionY = this.offsetY;
          console.info('Pan end');
          console.info(`Pan end timeStamp is: ${event.timestamp}`);
        })
      )

      Button('修改PanGesture触发条件')
        .onClick(() => {
          // 将PanGesture手势事件触发条件改为双指以任意方向滑动
          this.panOption.setDirection(PanDirection.All);
          this.panOption.setFingers(2);
        })
    }
  }
}
```

该示例展示了如何实现快滑手势的识别。

```TypeScript
// xxx.ets
@Entry
@Component
struct SwipeGestureExample {
  @State rotateAngle: number = 0;
  @State speed: number = 1;

  build() {
    Column() {
      Column() {
        Text('SwipeGesture speed\n' + this.speed)
        Text('SwipeGesture angle\n' + this.rotateAngle)
      }
      .border({ width: 3 })
      .width(300)
      .height(200)
      .margin(100)
      .rotate({ angle: this.rotateAngle })
      // 手指数量达到配置值且沿竖直方向快滑时触发该事件
      .gesture(
      SwipeGesture({ direction: SwipeDirection.Vertical })
        .onAction((event: GestureEvent) => {
          if (event) {
            this.speed = event.speed;
            this.rotateAngle = event.angle;
          }
        })
      )
    }.width('100%');
  }
}
```

该示例通过配置RotationGesture实现了双指旋转手势的识别。

```TypeScript
// xxx.ets
@Entry
@Component
struct RotationGestureExample {
  @State angle: number = 0;
  @State rotateValue: number = 0;

  build() {
    Column() {
      Column() {
        Text('RotationGesture angle:' + this.angle)
      }
      .height(200)
      .width(300)
      .padding(20)
      .border({ width: 3 })
      .margin(80)
      .rotate({ angle: this.angle })
      // 双指旋转触发该手势事件
      .gesture(
      RotationGesture()
        .onActionStart(() => {
          console.info('Rotation start');
        })
        .onActionUpdate((event: GestureEvent) => {
          if (event) {
            // 根据本次手势变化角度和已保存旋转角度，更新组件当前旋转角度。
            this.angle = this.rotateValue + event.angle;
          }
        })
        .onActionEnd(() => {
          // 手势结束时保存当前旋转角度，作为下一次旋转计算的初始值。
          this.rotateValue = this.angle;
          console.info('Rotation end');
        })
      )
    }.width('100%')
  }
}
```

该示例通过配置GestureGroup，实现了长按和拖动的组合手势顺序识别功能。

```TypeScript
// xxx.ets
@Entry
@Component
struct GestureGroupExample {
  @State count: number = 0;
  @State offsetX: number = 0;
  @State offsetY: number = 0;
  @State positionX: number = 0;
  @State positionY: number = 0;
  @State borderStyles: BorderStyle = BorderStyle.Solid;

  build() {
    Column() {
      Text('sequence gesture\n' + 'LongPress onAction:' + this.count + '\nPanGesture offset:\nX: ' + this.offsetX + '\n' + 'Y: ' + this.offsetY)
        .fontSize(15);
    }
    .translate({ x: this.offsetX, y: this.offsetY, z: 0 })
    .height(150)
    .width(200)
    .padding(20)
    .margin(20)
    .border({ width: 3, style: this.borderStyles })
    .gesture(
      // 以下组合手势为顺序识别，当长按手势事件未正常触发时则不会触发拖动手势事件
      GestureGroup(GestureMode.Sequence,
        LongPressGesture({ repeat: true })
          .onAction((event?: GestureEvent) => {
            if (event && event.repeat) {
              this.count++;
            }
            console.info('LongPress onAction');
          }),
        PanGesture()
          .onActionStart(() => {
            this.borderStyles = BorderStyle.Dashed;
            console.info('pan start');
          })
          .onActionUpdate((event?: GestureEvent) => {
            if (event) {
              this.offsetX = this.positionX + event.offsetX;
              this.offsetY = this.positionY + event.offsetY;
            }
            console.info('pan update');
          })
          .onActionEnd(() => {
            this.positionX = this.offsetX;
            this.positionY = this.offsetY;
            this.borderStyles = BorderStyle.Solid;
            console.info('pan end');
          })
      )
        .onCancel(() => {
          console.info('sequence gesture canceled');
        })
    );
  }
}
```
