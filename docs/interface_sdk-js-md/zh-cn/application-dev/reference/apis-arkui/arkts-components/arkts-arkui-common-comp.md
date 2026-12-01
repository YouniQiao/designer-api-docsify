# Common

Common通用接口

## Common

```TypeScript
Common()
```

构造器。

**起始版本：** 7

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CommonInterface-(): CommonAttribute--><!--Device-CommonInterface-(): CommonAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 汇总

### 装饰器

| 名称 | 说明 |
| --- | --- |
| [@AnimatableExtend](arkts-arkui-common-comp-animatableextend-d.md#animatableextend) | @AnimatableExtend装饰器用于自定义可动画的属性方法，该装饰器内定义的函数在动画过程中会被逐帧调用，直到动画结束。 |
| [@BuilderParam](arkts-arkui-common-comp-builderparam-d.md#builderparam) | \@BuilderParam用于装饰指向[@Builder](arkts-arkui-common-comp-con.md#builder)函数的变量，使自定义组件能够接收外部传入的\@Builder函数，实现UI内容的自定义渲染。适用于需要将父组件的UI构建逻辑传递给子组件、实现组件内容动态定制的场景。 |
| [@Component](arkts-arkui-common-comp-component-d.md#component) | \@Component装饰器能装饰struct关键字声明的结构体。struct被\@Component装饰后具备组件化的能力，可实现UI的封装与复用，适用于构建可复用的自定义组件、拆分复杂界面等场景。使用时需要实现build方法描述UI，一个struct只能被一个\@Component装饰。 |
| [@ComponentV2](arkts-arkui-common-comp-componentv2-d.md#componentv2) | @ComponentV2主要配合状态管理V2使用，相比[\@Component](../../../ui/state-management/arkts-create-custom-components.md#component)，@ComponentV2支持对象的深度观测和深度监听，装饰器易用性高、拓展性强，适用于需要深度观测嵌套对象状态的场景。除非特别说明，@ComponentV2装饰的自定义组件将与@Component装饰的自定义组件保持相同的行为。 |
| [@Computed](arkts-arkui-common-comp-computed-d.md#computed) | @Computed为方法装饰器，用于状态管理V2中，装饰getter方法，使其变为计算属性，其返回值会被缓存，仅当依赖的源数据发生变化时才重新计算，减少重复计算带来的开销。 |
| [@Concurrent](arkts-arkui-common-comp-concurrent-d.md#concurrent) | Defining Concurrent MethodDecorator |
| [@Consume](arkts-arkui-common-comp-consume-d.md#consume) | [@Provide](arkts-arkui-common-comp-provide-d.md#provide)和\@Consume配套使用，用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，实现跨组件层级的双向同步，适用于需要在多层嵌套组件间共享状态的场景，能够避免逐层传递的繁琐，简化组件间的通信逻辑。\@Consume装饰的变量作为数据消费方，通过别名或变量名与\@Provide装饰的变量建立双向绑定关系。当\@Provide或\@Consume装饰的变量发生变化时，变化会自动同步到对方。匹配规则：优先使用别名匹配，若未设置别名则使用变量名匹配。 |
| [@Consumer](arkts-arkui-common-comp-consumer-d.md#consumer) | [@Provider](arkts-arkui-common-comp-provider-d.md#provider)和@Consumer搭配使用，用于[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中，实现跨组件层级的数据双向同步。@Consumer装饰数据消费方，从数据源获取数据，适用于多层嵌套组件间需要共享和同步状态的场景，可避免通过多层组件逐级传递数据的繁琐操作，简化跨组件层级状态管理。如果@Consumer在组件树中未找到别名匹配的@Provider，将使用自身初始值，不进行数据同步。 |
| [@CustomDialog](arkts-arkui-common-comp-customdialog-d.md#customdialog) | Defining CustomDialog ClassDecorator |
| [@CustomEnv](arkts-arkui-common-comp-customenv-d.md#customenv) | 用于获取自定义环境变量。 |
| [@Entry](arkts-arkui-common-comp-entry-d.md#entry) | \@Entry装饰的自定义组件将作为UI页面的入口，被框架识别为页面的根组件，适用于构建独立UI页面的场景。 |
| [@Env](arkts-arkui-common-comp-env-d.md#env) | 定义Env PropertyDecorator。 |
| [@Event](arkts-arkui-common-comp-event-d.md#event) | @Event装饰回调方法，用于状态管理V2中，作为自定义组件的输出。@Event通常与@Param配合使用，@Param负责由父组件向子组件传递数据，@Event负责定义子组件向父组件传递消息的回调接口，适用于需要在子组件中触发父组件状态变更或事件处理的场景。 |
| [@Extend](arkts-arkui-common-comp-extend-d.md#extend) | \@Extend装饰器用于扩展指定组件的样式，支持在装饰的函数中统一定义多个样式属性，并可通过参数传递实现样式的灵活复用，适用于需要将相同样式应用到多个组件、减少样式代码重复的场景。 |
| [@Link](arkts-arkui-common-comp-link-d.md#link) | @Link用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，接收父组件传入的状态变量的引用，建立父子组件间的双向数据绑定。适用于需要在子组件中直接修改父组件状态、简化父子组件通信的场景。 |
| [@Local](arkts-arkui-common-comp-local-d.md#local) | @Local用于状态管理V2中，表示组件内部的状态，使得自定义组件内部的变量具有观测能力。适用于需要在自定义组件内部维护和观测局部状态的场景（如计数器、开关状态等）。使用@Local可以简化组件内部状态管理逻辑，当状态变化时自动触发UI刷新，无需手动管理。 |
| [@LocalBuilder](arkts-arkui-common-comp-localbuilder-d.md#localbuilder) | `@LocalBuilder`拥有和局部[`@Builder`](arkts-arkui-common-comp-con.md#builder)相同的功能，且比局部`@Builder`能够更好地确定组件的父子关系和状态管理的父子关系。适用于需要在自定义构建函数中维持组件父子关系，并保持状态管理同步的场景。开发指南参考：[`@LocalBuilder`装饰器：维持组件关系](../../../ui/state-management/arkts-localBuilder.md)。 |
| [@LocalStorageLink](arkts-arkui-common-comp-localstoragelink-d.md#localstoragelink) | @LocalStorageLink在[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)中使用，用于与[LocalStorage](../arkts-apis/arkts-arkui-localstorage-c.md)中指定键名对应的属性建立双向数据同步：@LocalStorageLink装饰的变量与LocalStorage中对应属性任一方发生变化时，变更均会同步到另一方。适用于需要在多个组件间共享UI状态并与LocalStorage保持数据实时同步的场景，可避免逐层传递数据，保证跨组件数据一致性。 |
| [@LocalStorageProp](arkts-arkui-common-comp-localstorageprop-d.md#localstorageprop) | @LocalStorageProp在[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)中使用，用于与[LocalStorage](../arkts-apis/arkts-arkui-localstorage-c.md)中指定键名对应的属性建立单向数据同步：LocalStorage中对应属性值的变更会同步到@LocalStorageProp装饰的变量，但仅修改@LocalStorageProp装饰的变量不会同步回LocalStorage。适用于需要在多个组件间共享LocalStorage且仅保持单向数据流的场景，可避免不必要的数据回写。 |
| [@Monitor](arkts-arkui-common-comp-monitor-d.md#monitor) | @Monitor装饰器在状态管理V2中用于监听状态变量修改，使得状态变量支持深度监听。适用于需要在状态变量或其嵌套属性发生变化时执行自定义逻辑（如数据同步、UI刷新、日志记录等）的场景。相比状态管理V1的@Watch，@Monitor支持深度监听嵌套对象属性的变化，并从API版本26.0.0开始支持通配符能力，可更灵活地匹配状态变量路径。 |
| [@ObjectLink](arkts-arkui-common-comp-objectlink-d.md#objectlink) | @ObjectLink用于状态管理V1中，接收\@Observed装饰的类的实例，并与父组件中的数据源建立双向数据绑定，适用于在子组件中独立观察并监听嵌套类属性并触发UI刷新的场景。 |
| [@Observed](arkts-arkui-common-comp-observed-d.md#observed) | \@Observed是类装饰器，用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)中，观察嵌套类对象的属性变化。 |
| [@ObservedV2](arkts-arkui-common-comp-observedv2-d.md#observedv2) | @ObservedV2是类装饰器，用于[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中。@ObservedV2与[@Trace](arkts-arkui-common-comp-trace-d.md#trace)配套使用，装饰类以及类中的属性，使得被装饰的类和属性具有深度观测的能力。相较于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)的[@Observed](arkts-arkui-common-comp-observed-d.md#observed)，@ObservedV2提供了更细粒度的属性级深度观测能力，适用于需要精确追踪嵌套对象属性变化并驱动UI更新的场景，能够有效提升状态管理的性能和灵活性。 |
| [@Once](arkts-arkui-common-comp-once-d.md#once) | @Once作为辅助装饰器，用于状态管理V2中，需要搭配[@Param](../../../ui/state-management/arkts-new-param.md)使用，适用于仅从外部初始化一次且不接受后续同步变化的场景。若未与@Param配合使用，@Once单独使用将编译报错。 |
| [@Param](arkts-arkui-common-comp-param-d.md#param) | @Param在[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中用于接收外部输入，实现父子组件之间的单向数据同步。适用于父组件需要向子组件单向传递状态数据的场景，能够简化组件间通信，保证数据流向清晰。@Param装饰的变量不允许在组件内部直接修改，如需子组件向父组件同步数据，请配合[@Event](arkts-arkui-common-comp-event-d.md#event)使用。 |
| [@Preview](arkts-arkui-common-comp-preview-d.md#preview) | 定义预览类装饰器。 |
| [@Prop](arkts-arkui-common-comp-prop-d.md#prop) | @Prop用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，接收外部传入值，并与父组件建立单向同步关系。当父组件中[@State](arkts-arkui-common-comp-state-d.md#state)等装饰的状态变量发生变化时，会同步更新到子组件中对应的@Prop变量，触发子组件重新渲染。@Prop采用单向数据流机制，子组件对@Prop变量的修改仅在子组件内部生效，不会反向同步到父组件。适用于子组件需要响应父组件状态变化但不需要反向修改的场景。 |
| [@Provide](arkts-arkui-common-comp-provide-d.md#provide) | \@Provide和[@Consume](arkts-arkui-common-comp-consume-d.md#consume)配套使用，用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，实现跨组件层级的双向同步，适用于需要跨越多层组件传递状态、避免逐层传递的场景，能够解决组件层级较深时状态传递繁琐的问题。\@Provide装饰的变量作为数据源，通过别名或变量名与\@Consume装饰的变量建立双向绑定关系。当\@Provide或\@Consume装饰的变量发生变化时，变化会自动同步到对方。 |
| [@Provider](arkts-arkui-common-comp-provider-d.md#provider) | @Provider和[@Consumer](arkts-arkui-common-comp-consumer-d.md#consumer)搭配使用，用于[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中，实现跨组件层级的数据双向同步。@Provider装饰数据提供方，为子组件提供数据，适用于组件层级较深、需要跨多层组件共享状态且避免逐层传递数据的场景，可简化状态管理流程，降低组件间的耦合度。 |
| [@Require](arkts-arkui-common-comp-require-d.md#require) | \@Require装饰器用于校验[\@Prop](../../../ui/state-management/arkts-prop.md)、[\@State](../../../ui/state-management/arkts-state.md)、[\@Provide](../../../ui/state-management/arkts-provide-and-consume.md)、[\@BuilderParam](../../../ui/state-management/arkts-builderparam.md)、[\@Param](../../../ui/state-management/arkts-new-param.md)和普通变量（无状态装饰器装饰的变量）是否需要构造传参。使用该装饰器装饰的变量，要求父组件在构造子组件时必须传入对应参数，否则在编译阶段报错，从而避免因参数缺失导致的运行时异常，适用于需要确保自定义组件必需参数被正确初始化的场景。 |
| [@Reusable](arkts-arkui-common-comp-reusable-d.md#reusable) | 为了降低反复创建销毁自定义组件带来的性能开销，开发者可以使用\@Reusable装饰\@Component装饰的自定义组件，实现组件复用。\@Reusable支持通过reuseId标识不同类型的可复用组件，提供aboutToReuse回调接收复用参数，并支持配置内存优化策略。该装饰器适用于列表滚动、频繁切换组件显示与隐藏等需要反复创建销毁组件的场景。 |
| [@ReusableV2](arkts-arkui-common-comp-reusablev2-d.md#reusablev2) | 为了降低反复创建销毁自定义组件带来的性能开销，开发者可以使用\@ReusableV2装饰[\@ComponentV2](arkts-arkui-common-comp-componentv2-d.md#componentv2)装饰的自定义组件，达成组件复用的效果，适用于列表滚动、频繁切换组件显示/隐藏等需要反复创建和销毁组件的场景，支持通过参数配置内存优化策略。 |
| [@Sendable](arkts-arkui-common-comp-sendable-d.md#sendable) | Defining Sendable ClassDecorator The Sendable decorator can be used only for classes. A class with this decorator is marked as sendable, and the class object can be shared globally. Since 12, the Sendable decorator can be used for function and typeAlias also. A function with this decorator is marked as sendable, and the function can be an shareable property of sendable-class object. A typeAlias with this decorator is marked as sendable, and the typeAlias can be used to declare properties, variables, and arguments that need to be assigned with sendable-function. |
| [@State](arkts-arkui-common-comp-state-d.md#state) | @State用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)，将自定义组件内的普通变量转变为状态变量，当状态变量变化时，触发组件内UI重新渲染。适用于需要在组件内管理可变状态的场景。 |
| [@StorageLink](arkts-arkui-common-comp-storagelink-d.md#storagelink) | @StorageLink是[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)的装饰器，用于与[AppStorage](../arkts-apis/arkts-arkui-appstorage-c.md)中指定键名的属性建立双向数据同步：当@StorageLink装饰的变量发生变化时，变更会同步到AppStorage中该键名对应的属性；当AppStorage中该键名对应的属性发生变化时，变更也会同步回@StorageLink装饰的变量。适用于需要跨页面、跨Ability共享AppStorage全局状态并与AppStorage保持双向数据同步的场景，可避免逐层传递状态数据，保证数据一致性。 |
| [@StorageProp](arkts-arkui-common-comp-storageprop-d.md#storageprop) | @StorageProp用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)中，与[AppStorage](../arkts-apis/arkts-arkui-appstorage-c.md)中对应的属性建立单向数据同步。AppStorage中对应属性的变化会同步到@StorageProp装饰的变量，但仅修改@StorageProp装饰的变量不会同步回AppStorage。适用于需要跨页面、跨Ability感知AppStorage全局状态变化且仅保持单向数据流的场景，可避免不必要的数据回写。 |
| [@Styles](arkts-arkui-common-comp-styles-d.md#styles) | \@Styles装饰器用于将多条样式设置提炼为一个方法，在组件声明处直接调用，实现自定义样式的定义与复用。适用于多个组件需要共享相同样式、减少重复代码、提升样式一致性维护效率的场景。 |
| [@SyncMonitor](arkts-arkui-common-comp-syncmonitor-d.md#syncmonitor) | @SyncMonitor用于[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)，同步监听状态变量修改，使得状态变量支持深度监听。适用于需要精确监听对象嵌套属性变化、数组元素修改等深层状态变化的场景，解决了传统监听方式无法感知深层属性变化的问题，提升状态管理的精确性和开发效率。 |
| [@Trace](arkts-arkui-common-comp-trace-d.md#trace) | @Trace是属性装饰器，用于[状态管理V2](../../../ui/state-management/arkts-state-management-overview.md#状态管理v2)中。[@ObservedV2](arkts-arkui-common-comp-observedv2-d.md#observedv2)与@Trace配套使用，装饰类以及类中的属性，使被装饰的类和属性具有深度观测能力，即能够深度观测嵌套对象中属性值的变化，并触发UI自动刷新，适用于需要精确观测和管理类属性变化状态的场景。 |
| [@Track](arkts-arkui-common-comp-track-d.md#track) | @Track用于状态管理V1中，通过装饰class对象的指定属性实现属性级精准观测。当被@Track装饰的属性发生变化时，系统仅更新依赖该属性的UI组件，从而减少不必要的UI重渲染。适用于class对象包含较多属性，需要减少冗余UI刷新、优化渲染性能的场景。 |
| [@Watch](arkts-arkui-common-comp-watch-d.md#watch) | @Watch装饰器用于[状态管理V1](../../../ui/state-management/arkts-state-management-overview.md#状态管理v1)中，监听状态变量的变化，并在变量变化时触发指定回调函数。适用于状态变量变化时需要自动执行联动逻辑、数据同步或计算衍生值的场景。 |

### 类

| 名称 | 说明 |
| --- | --- |
| [BaseCustomComponent](arkts-arkui-common-comp-basecustomcomponent-c.md) | 自定义组件基类，它是从类CustomComponent迁移过来的。 |
| [ChildrenMainSize](arkts-arkui-common-comp-childrenmainsize-c.md) | 维护List组件或ListItemGroup组件的子组件在主轴方向的大小信息，仅支持一对一绑定到List组件或ListItemGroup组件。 |
| [CommonMethod](arkts-arkui-common-comp-commonmethod-c.md) | CommonMethod. |
| [CommonShapeMethod](arkts-arkui-common-comp-commonshapemethod-c.md) | CommonShapeMethod |
| [ContentTransitionEffect](arkts-arkui-common-comp-contenttransitioneffect-c.md) | 定义内容切换时的过渡效果。 |
| [CustomComponent](arkts-arkui-common-comp-customcomponent-c.md) | 自定义组件 |
| [CustomComponentV2](arkts-arkui-common-comp-customcomponentv2-c.md) | 自定义组件V2 |
| [CustomEnvKey](arkts-arkui-common-comp-customenvkey-c.md) | 自定义环境变量的Key的类型。 |
| [DrawModifier](arkts-arkui-common-comp-drawmodifier-c.md) | DrawModifier可设置遮罩层（drawOverlay<sup>23+</sup>）、前景（drawForeground<sup>20+</sup>）、内容前景（drawFront）、内容（drawContent）和内容背景（drawBehind）的绘制方法，还提供主动触发重绘的方法[invalidate](arkts-arkui-common-comp-drawmodifier-c.md#invalidate)。每个DrawModifier实例只能设置到一个组件上，禁止重复设置。 |
| [DynamicNode](arkts-arkui-common-comp-dynamicnode-c.md) | Define DynamicNode. |
| [LayoutPolicy](arkts-arkui-common-comp-layoutpolicy-c.md) | 用于组件宽度和高度的布局策略。提供matchParent、wrapContent、fixAtIdealSize三种布局策略选项，分别用于组件自适应父组件布局、根据内容自适应但不超过父组件尺寸、根据内容自适应且可超过父组件尺寸的场景。 |
| [MutableBuilder](arkts-arkui-common-comp-mutablebuilder-c.md) | `MutableBuilder`继承自[WrappedBuilder](arkts-arkui-common-comp-wrappedbuilder-c.md)，用于封装[全局`@Builder`](../../../ui/state-management/arkts-builder.md#全局自定义构建函数)，并支持在运行时切换构建函数。需要根据状态或条件动态替换全局`@Builder`内容时，建议使用[mutableBuilder](../../../ui/state-management/arkts-mutableBuilder.md)函数创建`MutableBuilder`对象。其`builder`属性方法只能在自定义组件的`build`函数或`@Builder`装饰的函数内部被调用。 |
| [ProgressMask](arkts-arkui-common-comp-progressmask-c.md) | ProgressMask用于设置遮罩的进度、最大值和颜色。 |
| [RawInputEventWrapper](arkts-arkui-common-comp-rawinputeventwrapper-c.md) | 原始输入事件包装器类。 |
| [ReadonlyEnvKey](arkts-arkui-common-comp-readonlyenvkey-c.md) | 定义只读系统环境键。 |
| [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md) | 定义只读的系统环境变量Key，继承自[SystemEnvKey\<T\>](arkts-arkui-common-comp-systemenvkey-c.md)。 |
| [ScrollableCommonMethod](arkts-arkui-common-comp-scrollablecommonmethod-c.md) | CommonScrollableMethod |
| [ScrollResult](arkts-arkui-common-comp-scrollresult-c.md) | [OnWillScrollCallback](arkts-arkui-common-comp-onwillscrollcallback-t.md)返回值对象。 |
| [SystemEnvKey](arkts-arkui-common-comp-systemenvkey-c.md) | 系统环境变量Key对应的类型。 |
| [TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md) | TextInput、TextArea、Search的基础控制器。 |
| [TouchPadEvent](arkts-arkui-common-comp-touchpadevent-c.md) | 描述原始触控板事件。该事件独立于触摸、鼠标、轴事件和系统手势事件。 |
| [TouchResult](arkts-arkui-common-comp-touchresult-c.md) | 自定义事件分发结果，开发者通过返回结果来影响事件分发。 |
| [TouchTestInfo](arkts-arkui-common-comp-touchtestinfo-c.md) | 当前屏幕触点所在组件的坐标系、id和尺寸相关信息。 |
| [TransitionEffect](arkts-arkui-common-comp-transitioneffect-c.md) | TransitionEffect以函数的形式指定转场效果。 |
| [WrappedBuilder](arkts-arkui-common-comp-wrappedbuilder-c.md) | `WrappedBuilder`是`@Builder`函数的包装类，用于封装全局`@Builder`函数及其参数，实现按引用传递和动态调用。 |
| [WritableEnvKey](arkts-arkui-common-comp-writableenvkey-c.md) | 定义可写的系统环境变量Key集合，用于通过@Env装饰器获取对应的系统环境变量。可通过[WithEnv](arkts-arkui-withenv-comp-attribute.md#withenv)中的env方法设置局部环境变量值以影响后代组件渲染，具体示例请参见[示例2（设置局部布局方向）](../../../reference/apis-arkui/arkui-ts/ts-container-with-env.md#示例2设置局部布局方向)。 |
| [WritableSystemEnvKey](arkts-arkui-common-comp-writablesystemenvkey-c.md) | 定义可写的系统环境变量Key，继承自[SystemEnvKey\<T\>](arkts-arkui-common-comp-systemenvkey-c.md)。 |

<!--Del-->
### 类（系统接口）

| 名称 | 说明 |
| --- | --- |
| [View](arkts-arkui-common-comp-view-c-sys.md) | 自定义组件 |
<!--DelEnd-->

### 接口

| 名称 | 说明 |
| --- | --- |
| [AccessibilityHoverEvent](arkts-arkui-common-comp-accessibilityhoverevent-i.md) | 无障碍悬浮事件对象，用于获取触发无障碍悬浮事件时的详细信息，包括无障碍悬浮动作类型（type）、手指相对于组件/窗口/屏幕的坐标（x、y、windowX、windowY、displayX、displayY、globalDisplayX、globalDisplayY）等属性。 |
| [AlignRuleOption](arkts-arkui-common-comp-alignruleoption-i.md) | 相对布局组件中子组件的对齐规则。 |
| [AnimatableArithmetic](arkts-arkui-common-comp-animatablearithmetic-i.md) | 该接口定义非number数据类型的动画运算规则。对非number类型的数据（如数组、结构体、颜色等）做动画，需要实现AnimatableArithmetic\<T\>接口中加法、减法、乘法和判断相等函数，使得该数据能参与动画的插值运算和识别该数据是否发生改变。即定义它们为实现了AnimatableArithmetic\<T\>接口的类型。 |
| [AnimateParam](arkts-arkui-common-comp-animateparam-i.md) | 动画效果相关参数。 |
| [AreaChangeOptions](arkts-arkui-common-comp-areachangeoptions-i.md) | 区域变化相关的参数。 |
| [AttributeModifier](arkts-arkui-common-comp-attributemodifier-i.md) | 开发者需要自定义class实现AttributeModifier接口。 |
| [AxisEvent](arkts-arkui-common-comp-axisevent-i.md) |  |
| [BackgroundBlurStyleOptions](arkts-arkui-common-comp-backgroundblurstyleoptions-i.md) | 继承自[BlurStyleOptions](arkts-arkui-common-comp-blurstyleoptions-i.md)。 |
| [BackgroundBrightnessOptions](arkts-arkui-common-comp-backgroundbrightnessoptions-i.md) | 背景亮度选项。 |
| [BackgroundEffectOptions](arkts-arkui-common-comp-backgroundeffectoptions-i.md) | 背景效果参数。 |
| [BackgroundImageOptions](arkts-arkui-common-comp-backgroundimageoptions-i.md) | 定义背景图选项。 |
| [BackgroundOptions](arkts-arkui-common-comp-backgroundoptions-i.md) | background配置选项。 |
| [BaseEvent](arkts-arkui-common-comp-baseevent-i.md) | 基础事件类型。 |
| [BindOptions](arkts-arkui-common-comp-bindoptions-i.md) | 半模态、全模态的公共配置接口。 |
| [BlurOptions](arkts-arkui-common-comp-bluroptions-i.md) | 灰阶模糊参数。 |
| [BlurStyleOptions](arkts-arkui-common-comp-blurstyleoptions-i.md) | 模糊样式选项，用于配置模糊效果的深浅色模式、取色模式、灰阶模糊参数和模糊程度。 |
| [BorderImageOption](arkts-arkui-common-comp-borderimageoption-i.md) | 图片边框或者渐变色边框设置接口。 |
| [BuilderDecoratorConfig](arkts-arkui-common-comp-builderdecoratorconfig-i.md) | 定义BuilderDecoratorConfig接口。 |
| [Callback](arkts-arkui-common-comp-callback-i.md) | 定义基础的回调函数。 |
| [CaretOffset](arkts-arkui-common-comp-caretoffset-i.md) | 光标相对输入框的位置信息。 |
| [ClickEffect](arkts-arkui-common-comp-clickeffect-i.md) | 定义点击回弹效果。 |
| [ClickEvent](arkts-arkui-common-comp-clickevent-i.md) | 继承于[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md) | 开发者需要自定义class实现ContentModifier接口。 |
| [ComponentOptions](arkts-arkui-common-comp-componentoptions-i.md) | 自定义组件参数，用于配置是否支持组件冻结和全局复用池，适用于需要优化自定义组件性能表现和提升组件复用效率的场景。 |
| [Configuration](arkts-arkui-common-comp-configuration-i.md) | 数据类型。用于设置颜色模式和字体缩放倍数。 |
| [ContentCoverOptions](arkts-arkui-common-comp-contentcoveroptions-i.md) | 继承自[BindOptions](arkts-arkui-common-comp-bindoptions-i.md)。 |
| [ContentModifier](arkts-arkui-common-comp-contentmodifier-i.md) | 开发者需要自定义class实现ContentModifier接口。 |
| [ContextMenuAnimationOptions](arkts-arkui-common-comp-contextmenuanimationoptions-i.md) | 长按预览时显示的样式信息。 |
| [ContextMenuOptions](arkts-arkui-common-comp-contextmenuoptions-i.md) | 菜单项的信息。 |
| [CrownEvent](arkts-arkui-common-comp-crownevent-i.md) | 组件接收表冠事件的数据结构。内容包括时间戳、旋转角速度、旋转角度、表冠动作和阻止事件冒泡。 |
| [CustomPopupOptions](arkts-arkui-common-comp-custompopupoptions-i.md) | 弹出自定义气泡的信息。 |
| [DateRange](arkts-arkui-common-comp-daterange-i.md) | 日期区间，用于描述起止日期区间。 |
| [DismissContentCoverAction](arkts-arkui-common-comp-dismisscontentcoveraction-i.md) |  |
| [DismissPopupAction](arkts-arkui-common-comp-dismisspopupaction-i.md) | 气泡关闭的信息。 |
| [DismissSheetAction](arkts-arkui-common-comp-dismisssheetaction-i.md) | 半模态关闭前的回调。 |
| [DragEvent](arkts-arkui-common-comp-dragevent-i.md) | 拖拽事件信息。 |
| [DragInteractionOptions](arkts-arkui-common-comp-draginteractionoptions-i.md) | 设置拖拽过程中预览图浮起的交互模式。 |
| [DragItemInfo](arkts-arkui-common-comp-dragiteminfo-i.md) | 定义拖拽过程中拖拽项的相关信息。 |
| [DragPreviewOptions](arkts-arkui-common-comp-dragpreviewoptions-i.md) | 设置拖拽过程中预览图处理模式及数量角标的显示。 |
| [DropOptions](arkts-arkui-common-comp-dropoptions-i.md) | 设置落入过程的参数。 |
| [EdgeEffectOptions](arkts-arkui-common-comp-edgeeffectoptions-i.md) | edgeEffect属性参数对象。 |
| [EditModeOptions](arkts-arkui-common-comp-editmodeoptions-i.md) | List/Grid组件编辑模式选项属性参数对象。 |
| [EntryOptions](arkts-arkui-common-comp-entryoptions-i.md) | 页面入口配置选项，用于在\@Entry装饰页面时配置路由名称、状态存储和共享存储等参数。 |
| [EventTarget](arkts-arkui-common-comp-eventtarget-i.md) | [BaseEvent](arkts-arkui-common-comp-baseevent-i.md)中参数target的类型。 |
| [ExpectedFrameRateRange](arkts-arkui-common-comp-expectedframeraterange-i.md) | 设置动画期望的帧率。 |
| [FadingEdgeOptions](arkts-arkui-common-comp-fadingedgeoptions-i.md) | fadingEdge属性边缘渐隐参数对象。 |
| [FocusAxisEvent](arkts-arkui-common-comp-focusaxisevent-i.md) | 焦点轴事件的对象说明，继承于[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [FocusMovement](arkts-arkui-common-comp-focusmovement-i.md) | 设置对应的按键对应的走焦目的组件，缺省则遵循默认走焦规则。 |
| [ForegroundBlurStyleOptions](arkts-arkui-common-comp-foregroundblurstyleoptions-i.md) | 继承自[BlurStyleOptions](arkts-arkui-common-comp-blurstyleoptions-i.md)，内容模糊样式选项。 |
| [ForegroundEffectOptions](arkts-arkui-common-comp-foregroundeffectoptions-i.md) | 前景效果参数，用于配置组件前景的模糊半径，控制前景内容的模糊程度。 |
| [GeometryInfo](arkts-arkui-common-comp-geometryinfo-i.md) | 父组件（自定义组件）布局信息。在onMeasureSize和onPlaceChildren方法中，可通过selfLayoutInfo参数获取GeometryInfo对象，其中包含父组件的边框宽度、外边距和内边距信息，开发者在计算子组件布局时需要考虑这些信息。 |
| [GeometryTransitionOptions](arkts-arkui-common-comp-geometrytransitionoptions-i.md) |  |
| [GestureModifier](arkts-arkui-common-comp-gesturemodifier-i.md) | 开发者需要自定义class实现GestureModifier接口。 |
| [HistoricalPoint](arkts-arkui-common-comp-historicalpoint-i.md) | 历史点信息。 |
| [HorizontalAlignParam](arkts-arkui-common-comp-horizontalalignparam-i.md) | 定义相对容器的水平对齐规则。 |
| [HoverEvent](arkts-arkui-common-comp-hoverevent-i.md) | 继承于[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [ICurve](arkts-arkui-common-comp-icurve-i.md) | 曲线对象。 |
| [IMonitor](arkts-arkui-common-comp-imonitor-i.md) | 当监听的状态变量变化时，状态管理框架侧将回调开发者注册的函数，并传入变化信息。变化信息的类型为IMonitor。 |
| [IMonitorValue](arkts-arkui-common-comp-imonitorvalue-i.md) | @Monitor监听状态变量变化的具体信息，通过IMonitor的value接口获取。T为状态变量类型。 |
| [InputCounterOptions](arkts-arkui-common-comp-inputcounteroptions-i.md) | 计数器的配置项。 |
| [InputEventInterceptResult](arkts-arkui-common-comp-inputeventinterceptresult-i.md) | 输入事件拦截结果接口，用于监听器回调[InputEventListener](arkts-arkui-common-comp-inputeventlistener-t.md)返回是否拦截的决策。 |
| [InputEventMonitor](arkts-arkui-common-comp-inputeventmonitor-i.md) | 输入事件监听器标识对象。 |
| [InvertOptions](arkts-arkui-common-comp-invertoptions-i.md) | 前景智能取反色。基于灰度阈值区间决定反色取值，参见[invert](arkts-arkui-common-comp-commonmethod-c.md#invert-1)中的详细机制说明。 |
| [ItemDragEventHandler](arkts-arkui-common-comp-itemdrageventhandler-i.md) | 定义拖拽事件 |
| [ItemDragInfo](arkts-arkui-common-comp-itemdraginfo-i.md) | 拖拽点信息对象。 |
| [KeyEvent](arkts-arkui-common-comp-keyevent-i.md) | 按键事件信息。 |
| [KeyframeAnimateParam](arkts-arkui-common-comp-keyframeanimateparam-i.md) | 动画选项设置。 |
| [KeyframeState](arkts-arkui-common-comp-keyframestate-i.md) | 关键帧状态设置。 |
| [Layoutable](arkts-arkui-common-comp-layoutable-i.md) | 子组件布局信息。Layoutable对象由ArkUI框架在onPlaceChildren调用时创建并传入，包含子组件的测量结果和唯一标识。开发者通过Layoutable的layout方法设置子组件位置，通过getMargin、getPadding、getBorderWidth方法获取子组件的边距信息用于精确布局计算。 |
| [LinearGradient](arkts-arkui-common-comp-lineargradient-i.md) | Linear Gradient Interface |
| [LinearGradientBlurOptions](arkts-arkui-common-comp-lineargradientbluroptions-i.md) |  |
| [LinearGradientOptions](arkts-arkui-common-comp-lineargradientoptions-i.md) | 线性渐变的参数。 |
| [LocalizedAlignRuleOptions](arkts-arkui-common-comp-localizedalignruleoptions-i.md) | 相对布局组件中子组件的对齐规则。 |
| [LocalizedHorizontalAlignParam](arkts-arkui-common-comp-localizedhorizontalalignparam-i.md) | 定义相对容器的水平对齐规则。 |
| [LocalizedVerticalAlignParam](arkts-arkui-common-comp-localizedverticalalignparam-i.md) | 定义相对容器的纵向对齐规则。 |
| [Measurable](arkts-arkui-common-comp-measurable-i.md) | 子组件测量信息。Measurable对象由ArkUI框架在onMeasureSize调用时创建并传入，用于测量阶段。与Layoutable（用于布局阶段）不同，Measurable主要用于测量子组件尺寸，开发者通过measure方法设置约束条件并获取测量结果。Measurable和Layoutable是同一子组件在不同布局阶段的两种表示形式。 |
| [MeasureResult](arkts-arkui-common-comp-measureresult-i.md) | 测量后的组件布局信息。 |
| [MenuElement](arkts-arkui-common-comp-menuelement-i.md) | 菜单项的图标、文本和交互信息。 |
| [MenuGridStyleOptions](arkts-arkui-common-comp-menugridstyleoptions-i.md) | 菜单栅格样式选项。 |
| [MenuMaskType](arkts-arkui-common-comp-menumasktype-i.md) | 设置蒙层样式。 |
| [MenuOptions](arkts-arkui-common-comp-menuoptions-i.md) | 配置弹出菜单的参数，继承自[ContextMenuOptions](arkts-arkui-common-comp-contextmenuoptions-i.md)。 |
| [MonitorDecoratorOptions](arkts-arkui-common-comp-monitordecoratoroptions-i.md) | @Monitor装饰器的配置选项。 |
| [MotionBlurAnchor](arkts-arkui-common-comp-motionbluranchor-i.md) | 运动模糊锚点坐标。 |
| [MotionBlurOptions](arkts-arkui-common-comp-motionbluroptions-i.md) | 运动模糊选项。 |
| [MotionPathOptions](arkts-arkui-common-comp-motionpathoptions-i.md) | 路径动画的运动路径参数选项。 |
| [MouseEvent](arkts-arkui-common-comp-mouseevent-i.md) | 继承于[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。 |
| [MouseHistoricalPoint](arkts-arkui-common-comp-mousehistoricalpoint-i.md) | 鼠标事件历史点信息。 |
| [MultiShadowOptions](arkts-arkui-common-comp-multishadowoptions-i.md) | 投影样式参数。 |
| [NestedScrollOptions](arkts-arkui-common-comp-nestedscrolloptions-i.md) | nestedScroll属性参数对象。 |
| [OverlayOffset](arkts-arkui-common-comp-overlayoffset-i.md) | 设置浮层基于自身左上角的偏移量。浮层默认处于组件左上角。 |
| [OverlayOptions](arkts-arkui-common-comp-overlayoptions-i.md) | 浮层的定位。 |
| [PickerComponentTextStyle](arkts-arkui-common-comp-pickercomponenttextstyle-i.md) | 定义DatePickerComponent与UIPickerComponent共用的文本样式。 |
| [PickerDialogButtonStyle](arkts-arkui-common-comp-pickerdialogbuttonstyle-i.md) | 提供选择器按钮样式的接口。 |
| [PickerTextStyle](arkts-arkui-common-comp-pickertextstyle-i.md) | 选择器组件的文本样式，用于配置选择器中显示文本的外观属性。 |
| [PixelRoundPolicy](arkts-arkui-common-comp-pixelroundpolicy-i.md) | 指定组件级像素取整的方向。 |
| [PixelStretchEffectOptions](arkts-arkui-common-comp-pixelstretcheffectoptions-i.md) | 像素扩展属性集合，用于描述像素扩展的信息。 |
| [PopupBorderLinearGradient](arkts-arkui-common-comp-popupborderlineargradient-i.md) | 弹出边框线性渐变色。 |
| [PopupCommonOptions](arkts-arkui-common-comp-popupcommonoptions-i.md) | 配置弹出气泡的参数。使用[UIContext](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md)中的[getPromptAction()](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md#getpromptaction)方法获取到[PromptAction](../arkts-apis/arkts-arkui-arkui-uicontext-promptaction-c.md)对象，再通过该对象调用[openPopup](../arkts-apis/arkts-arkui-arkui-uicontext-promptaction-c.md#openpopup)和[updatePopup](../arkts-apis/arkts-arkui-arkui-uicontext-promptaction-c.md#updatepopup)时传入的options参数。 |
| [PopupMaskType](arkts-arkui-common-comp-popupmasktype-i.md) | 设置遮罩层颜色。 |
| [PopupMessageOptions](arkts-arkui-common-comp-popupmessageoptions-i.md) | 气泡文本的样式。 |
| [PopupOptions](arkts-arkui-common-comp-popupoptions-i.md) | 基础气泡的信息。 |
| [PopupStateChangeParam](arkts-arkui-common-comp-popupstatechangeparam-i.md) | 气泡的显示状态。 |
| [PreviewConfiguration](arkts-arkui-common-comp-previewconfiguration-i.md) | 配置自定义拖拽过程中的预览图样式。 |
| [PreviewParams](arkts-arkui-common-comp-previewparams-i.md) | @Preview参数对象。 |
| [ProvideOptions](arkts-arkui-common-comp-provideoptions-i.md) | ProvideOptions是\@Provide的选项。允许在同一组件树上通过allowOverride重写同名的\@Provide，适用于子组件需要覆盖父组件同名\@Provide值的场景，提高了跨层级状态管理的灵活性。具体例子可见[\@Provide支持allowOverride参数](../../../ui/state-management/arkts-provide-and-consume.md#provide支持allowoverride参数)。 |
| [RadialGradientOptions](arkts-arkui-common-comp-radialgradientoptions-i.md) | 径向渐变参数。 |
| [Rectangle](arkts-arkui-common-comp-rectangle-i.md) | 矩形区域类型。 |
| [RectResult](arkts-arkui-common-comp-rectresult-i.md) | 位置和尺寸类型，用于描述组件的位置和宽高。 |
| [ResponseRegion](arkts-arkui-common-comp-responseregion-i.md) | 由输入工具类型、触摸位置和大小组成的触摸热区。 |
| [ReusableOptions](arkts-arkui-common-comp-reusableoptions-i.md) | 可复用自定义组件的参数，用于配置内存优化策略，适用于需要降低可复用自定义组件内存使用量的场景。 |
| [ReuseOptions](arkts-arkui-common-comp-reuseoptions-i.md) | 复用选项，用于配置复用标识ID，相同复用标识ID的组件会被互相复用，提高复用匹配的精确度。 |
| [RotateAngleOptions](arkts-arkui-common-comp-rotateangleoptions-i.md) | 指定各轴旋转角的旋转参数选项。 |
| [RotateOptions](arkts-arkui-common-comp-rotateoptions-i.md) | 组件旋转参数。 |
| [ScaleOptions](arkts-arkui-common-comp-scaleoptions-i.md) | 定义缩放选项。 |
| [SelectionOptions](arkts-arkui-common-comp-selectionoptions-i.md) | setTextSelection选中文字时的配置。 |
| [ShadowOptions](arkts-arkui-common-comp-shadowoptions-i.md) | 阴影属性集合，用于设置阴影的模糊半径、阴影的颜色、X轴和Y轴的偏移量。 |
| [sharedTransitionOptions](arkts-arkui-common-comp-sharedtransitionoptions-i.md) | 共享元素转场动效参数。 |
| [SheetDismiss](arkts-arkui-common-comp-sheetdismiss-i.md) | 控制半模态的关闭。 |
| [SheetOptions](arkts-arkui-common-comp-sheetoptions-i.md) | 继承自[BindOptions](arkts-arkui-common-comp-bindoptions-i.md)。 |
| [SheetTitleOptions](arkts-arkui-common-comp-sheettitleoptions-i.md) | 半模态面板的标题。 |
| [SizeResult](arkts-arkui-common-comp-sizeresult-i.md) | 组件尺寸信息。 |
| [SmartGestureShortcutOptions](arkts-arkui-common-comp-smartgestureshortcutoptions-i.md) | 智慧手势响应行为配置对象。 |
| [SpringBackAction](arkts-arkui-common-comp-springbackaction-i.md) | 控制半模态关闭前的回弹。 |
| [StateStyles](arkts-arkui-common-comp-statestyles-i.md) | 组件不同状态下的样式。 |
| [SweepGradientOptions](arkts-arkui-common-comp-sweepgradientoptions-i.md) | 角度渐变参数。 |
| [SystemAdaptiveOptions](arkts-arkui-common-comp-systemadaptiveoptions-i.md) | 系统自适应调节参数，系统会默认开启根据芯片算力进行自适应效果调节的能力。 |
| [TextContentControllerOptions](arkts-arkui-common-comp-textcontentcontrolleroptions-i.md) | 用于设置输入框插入字符时的配置选项。 |
| [TextDecorationOptions](arkts-arkui-common-comp-textdecorationoptions-i.md) | 文本装饰线的配置项。 |
| [TipsOptions](arkts-arkui-common-comp-tipsoptions-i.md) | 悬浮气泡自定义参数。 |
| [TouchEvent](arkts-arkui-common-comp-touchevent-i.md) | 继承于[BaseEvent](arkts-arkui-common-comp-baseevent-i.md)。在非事件注入场景下，changedTouches是按屏幕刷新率重采样的点，而touches是按器件刷新率上报的点，因此changedTouches与touches的数据可能不同。 |
| [TouchObject](arkts-arkui-common-comp-touchobject-i.md) | 触摸事件类型。 |
| [TouchPadEventContact](arkts-arkui-common-comp-touchpadeventcontact-i.md) | 描述原始触控板事件中的单个触点。 |
| [TranslateOptions](arkts-arkui-common-comp-translateoptions-i.md) | 定义平移选项。 |
| [UICommonEvent](arkts-arkui-common-comp-uicommonevent-i.md) | 用于设置基础事件回调。方法入参为undefined的时候，重置对应的事件回调。 |
| [UIGestureEvent](arkts-arkui-common-comp-uigestureevent-i.md) | 用于设置组件绑定的手势。 |
| [UIScrollableCommonEvent](arkts-arkui-common-comp-uiscrollablecommonevent-i.md) | 用于设置滚动事件回调。 |
| [VersionCondition](arkts-arkui-common-comp-versioncondition-i.md) | 定义VersionCondition接口。 |
| [VerticalAlignParam](arkts-arkui-common-comp-verticalalignparam-i.md) | 定义相对容器的垂直对齐规则。 |
| [VisibleAreaEventOptions](arkts-arkui-common-comp-visibleareaeventoptions-i.md) | 关于区域变化相关的参数。 |
| [LayoutBorderInfo](arkts-arkui-common-comp-layoutborderinfo-i.md) | 子组件边框信息。 |
| [LayoutChild](arkts-arkui-common-comp-layoutchild-i.md) | 布局和测量发生时，框架传递给子组件的信息。 |
| [LayoutInfo](arkts-arkui-common-comp-layoutinfo-i.md) | 子组件布局位置信息。 |
| [TransitionOptions](arkts-arkui-common-comp-transitionoptions-i.md) | TransitionOptions通过指定结构体内的参数来指定转场效果。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [BlurSnapshotOptions](arkts-arkui-common-comp-blursnapshotoptions-i-sys.md) | 模糊快照优化选项。设置该对象后，将开启模糊优化。 |
| [DepthColorRGB](arkts-arkui-common-comp-depthcolorrgb-i-sys.md) | 深度空间中的RGB颜色。用于为组件设置空间效果参数。 |
| [DepthVector3](arkts-arkui-common-comp-depthvector3-i-sys.md) | 深度空间中的三维向量。用于为组件设置空间效果参数。 |
| [DepthVector4](arkts-arkui-common-comp-depthvector4-i-sys.md) | 深度空间中的4D向量。用于为组件设置空间效果参数。 |
| [EdgeLightParams](arkts-arkui-common-comp-edgelightparams-i-sys.md) | 定义边缘流光效果参数。 |
| [GravityCenterOptions](arkts-arkui-common-comp-gravitycenteroptions-i-sys.md) | 定义引力中心参数。 |
| [LightSource](arkts-arkui-common-comp-lightsource-i-sys.md) | 一个组件支持添加1个光源。 |
| [PixelMapMock](arkts-arkui-common-comp-pixelmapmock-i-sys.md) | 带有release函数的像素图对象。 |
| [PointLightStyle](arkts-arkui-common-comp-pointlightstyle-i-sys.md) | 通过设置光源和被照亮的类型实现点光源照亮周围组件的UI效果。 |
| [SafeAreaInsetEdgeConfig](arkts-arkui-common-comp-safeareainsetedgeconfig-i-sys.md) | 单个边缘内容及其布局配置。 |
| [SafeAreaInsetOptions](arkts-arkui-common-comp-safeareainsetoptions-i-sys.md) | 组件四边的完整边缘内容配置。 |
| [SheetTitleBarBackgroundBlurOptions](arkts-arkui-common-comp-sheettitlebarbackgroundbluroptions-i-sys.md) | 标题栏背景模糊效果层的自定义参数，所有子属性均为可选，未设置的属性使用系统默认值。 |
| [SpatialEffectParams](arkts-arkui-common-comp-spatialeffectparams-i-sys.md) | 空间效果选项。用于为组件设置空间效果参数。 |
| [SpatialPosition](arkts-arkui-common-comp-spatialposition-i-sys.md) | 三维空间中的空间角位置。用于为组件设置空间效果参数。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [AccessibilityActionInterceptCallback](arkts-arkui-common-comp-accessibilityactioninterceptcallback-t.md) | 定义onAccessibilityActionIntercept中使用的回调类型。 |
| [AccessibilityCallback](arkts-arkui-common-comp-accessibilitycallback-t.md) | 提供开启无障碍模式后的无障碍悬浮回调事件类型。 |
| [AccessibilityFocusCallback](arkts-arkui-common-comp-accessibilityfocuscallback-t.md) | 定义onAccessibilityFocus中使用的回调类型。 |
| [AccessibilityTransparentCallback](arkts-arkui-common-comp-accessibilitytransparentcallback-t.md) | 提供开启朗读类辅助应用后未能被无障碍悬浮响应的触摸事件回调类型。 |
| [AnimatableRectShape](arkts-arkui-common-comp-animatablerectshape-t.md) | 导入AnimatableRectShape类型对象。 |
| [AnimationRange](arkts-arkui-common-comp-animationrange-t.md) | 动画开始和结束时相对预览原图缩放比例。 |
| [AreaChangeCallback](arkts-arkui-common-comp-areachangecallback-t.md) | 组件区域变化事件的回调类型。 |
| [BorderRadiusType](arkts-arkui-common-comp-borderradiustype-t.md) | 圆角类型。 |
| [BuilderCallback](arkts-arkui-common-comp-buildercallback-t.md) | `BuilderCallback`是全局`@Builder`函数的类型别名，作为`mutableBuilder`函数的入参类型，用于指定待封装的全局`@Builder`函数。 |
| [BuilderMethodDecorator](arkts-arkui-common-comp-buildermethoddecorator-t.md) | 定义带配置的Builder装饰器类型。 |
| [CircleShape](arkts-arkui-common-comp-circleshape-t.md) | 导入CircleShape类型对象。 |
| [ComponentContent](arkts-arkui-common-comp-componentcontent-t.md) | 组件内容的实体封装。 |
| [Context](arkts-arkui-common-comp-context-t.md) | 返回当前组件所在Ability的Context，Context的具体类型为当前Ability关联的Context对象。例如：在UIAbility窗口中的页面调用该接口，返回类型为UIAbilityContext。在ExtensionAbility窗口中的页面调用该接口，返回类型为ExtensionContext。 |
| [CustomBuilder](arkts-arkui-common-comp-custombuilder-t.md) | 定义CustomBuilder类型。 |
| [CustomBuilderT](arkts-arkui-common-comp-custombuildert-t.md) | 定义带参数的CustomBuilder类型 |
| [DataLoadParams](arkts-arkui-common-comp-dataloadparams-t.md) | 落入操作时使用的数据加载参数。 |
| [DataSyncOptions](arkts-arkui-common-comp-datasyncoptions-t.md) | 作为startDataLoading的入参对象。 |
| [DragSpringLoadingConfiguration](arkts-arkui-common-comp-dragspringloadingconfiguration-t.md) | 定义拖拽的悬停检测配置参数的接口。 |
| [DrawContext](arkts-arkui-common-comp-drawcontext-t.md) | DrawContext |
| [EllipseShape](arkts-arkui-common-comp-ellipseshape-t.md) | 导入EllipseShape类型对象。 |
| [EnvDecorator](arkts-arkui-common-comp-envdecorator-t.md) | 定义EnvDecorator属性装饰器类型。 |
| [ExtendVersionDecorator](arkts-arkui-common-comp-extendversiondecorator-t.md) | 定义带版本控制的Extend装饰器类型。 |
| [Filter](arkts-arkui-common-comp-filter-t.md) | 导入Filter类型对象。 |
| [FractionStop](arkts-arkui-common-comp-fractionstop-t.md) | 定义模糊段。 |
| [GestureCollectInterceptCallback](arkts-arkui-common-comp-gesturecollectinterceptcallback-t.md) | 定义在[onGestureCollectIntercept](arkts-arkui-common-comp-commonmethod-c.md#ongesturecollectintercept)中使用的回调类型。 |
| [GestureRecognizerJudgeBeginCallback](arkts-arkui-common-comp-gesturerecognizerjudgebegincallback-t.md) | 自定义手势识别器判定回调类型。 |
| [HandednessFollowMode](arkts-arkui-common-comp-handednessfollowmode-t.md) | 握持习惯跟随模式的枚举。 |
| [HoverCallback](arkts-arkui-common-comp-hovercallback-t.md) | hover事件的回调类型。 |
| [ImageModifier](arkts-arkui-common-comp-imagemodifier-t.md) | ImageModifier |
| [InputEventListener](arkts-arkui-common-comp-inputeventlistener-t.md) | 输入事件监听器回调函数类型。 |
| [IntentionCode](arkts-arkui-common-comp-intentioncode-t.md) | 按键对应的意图。 |
| [Matrix4Transit](arkts-arkui-common-comp-matrix4transit-t.md) | 为普通方法导入Matrix4Transit类型对象。 @typedef { import('../api/@ohos.matrix4').default.Matrix4Transit } Matrix4Transit |
| [MonitorDecorator](arkts-arkui-common-comp-monitordecorator-t.md) | @Monitor装饰器的实际类型。 |
| [NavDestinationInfo](arkts-arkui-common-comp-navdestinationinfo-t.md) | NavDestinationInfo实例对象。 |
| [NavigationInfo](arkts-arkui-common-comp-navigationinfo-t.md) | NavigationInfo实例对象。 |
| [OnDidStopDraggingCallback](arkts-arkui-common-comp-ondidstopdraggingcallback-t.md) | 滚动组件在结束拖拽时触发的回调。 |
| [OnDragEventCallback](arkts-arkui-common-comp-ondrageventcallback-t.md) | 拖拽事件的回调函数。 |
| [OnGetPreviewBadgeCallback](arkts-arkui-common-comp-ongetpreviewbadgecallback-t.md) | 即将启动多选长按聚拢动画时，触发用于获取选中数量的回调。 |
| [OnItemDragStartCallback](arkts-arkui-common-comp-onitemdragstartcallback-t.md) | 开始拖拽列表或网格元素时触发的回调。 |
| [OnMoveHandler](arkts-arkui-common-comp-onmovehandler-t.md) | 定义数据源拖拽回调。 |
| [OnNeedSoftkeyboardCallback](arkts-arkui-common-comp-onneedsoftkeyboardcallback-t.md) | 当绑定该方法的组件判断是否需要键盘时，将触发此回调。前提条件：组件需可获焦，否则本接口不生效。 |
| [OnScrollCallback](arkts-arkui-common-comp-onscrollcallback-t.md) | 滚动组件滑动时触发的回调。 |
| [OnVisibleIndexesChangeCallback](arkts-arkui-common-comp-onvisibleindexeschangecallback-t.md) | 懒加载布局容器[LazyColumnLayout](arkts-arkui-lazycolumnlayout-comp-attribute.md#lazycolumnlayout)、[LazyVGridLayout](arkts-arkui-lazyvgridlayout-comp.md)、[LazyVWaterFlowLayout](arkts-arkui-lazyvwaterflowlayout-comp.md#lazyvwaterflowlayout)所显示的子组件索引发生变化时的回调类型。 |
| [OnWillScrollCallback](arkts-arkui-common-comp-onwillscrollcallback-t.md) | 滚动组件滑动前触发的回调。 |
| [OnWillStopDraggingCallback](arkts-arkui-common-comp-onwillstopdraggingcallback-t.md) | 滚动组件划动离手时触发的回调。 |
| [Optional](arkts-arkui-common-comp-optional-t.md) | 定义可选类型，其值可以是undefined。 |
| [PathShape](arkts-arkui-common-comp-pathshape-t.md) | 导入PathShape类型对象。 |
| [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | 图像像素类，用于读取或写入图像数据以及获取图像信息。 |
| [PointerStyle](arkts-arkui-common-comp-pointerstyle-t.md) | 光标样式。 |
| [PopupStateChangeCallback](arkts-arkui-common-comp-popupstatechangecallback-t.md) | 气泡状态变化事件回调。 |
| [PromptActionDialogController](arkts-arkui-common-comp-promptactiondialogcontroller-t.md) | 从promptAction导入弹出框控制器类型 |
| [RectShape](arkts-arkui-common-comp-rectshape-t.md) | 导入RectShape类型对象。 |
| [ReuseIdCallback](arkts-arkui-common-comp-reuseidcallback-t.md) | 获取复用标识ID的回调方法。 |
| [ReusePoolOwnership](arkts-arkui-common-comp-reusepoolownership-t.md) | 全局复用池的持有类型。 |
| [RouterPageInfo](arkts-arkui-common-comp-routerpageinfo-t.md) | RouterPageInfo实例对象。 |
| [ShouldBuiltInRecognizerParallelWithCallback](arkts-arkui-common-comp-shouldbuiltinrecognizerparallelwithcallback-t.md) | 系统内置手势与响应链上其他组件的手势设置并行关系的回调事件类型。 |
| [ShouldRecognizerParallelWithCallback](arkts-arkui-common-comp-shouldrecognizerparallelwithcallback-t.md) | 手势与响应链上其他组件的手势设置并行关系的回调事件类型。 |
| [SizeChangeCallback](arkts-arkui-common-comp-sizechangecallback-t.md) | 组件区域变化时的回调类型。 |
| [SpringLoadingContext](arkts-arkui-common-comp-springloadingcontext-t.md) | 定义回调上下文信息的类，用于在悬停检测回调中传递给应用程序，使其能访问拖拽状态。 |
| [StylesVersionDecorator](arkts-arkui-common-comp-stylesversiondecorator-t.md) | 定义带版本控制的Styles装饰器类型。 |
| [Summary](arkts-arkui-common-comp-summary-t.md) | 拖拽相关数据的简介。 |
| [SymbolGlyphModifier](arkts-arkui-common-comp-symbolglyphmodifier-t.md) | SymbolGlyphModifier类型，用于设置自定义图标小符号。 |
| [SystemUiMaterial](arkts-arkui-common-comp-systemuimaterial-t.md) | 系统材质对象基类。 |
| [Theme](arkts-arkui-common-comp-theme-t.md) | 主题对象。 |
| [TipsMessageType](arkts-arkui-common-comp-tipsmessagetype-t.md) | 悬浮气泡弹窗信息。 |
| [TouchTestDoneCallback](arkts-arkui-common-comp-touchtestdonecallback-t.md) | 动态指定手势识别器是否参与手势处理的回调事件类型，回调内参数的生命周期跟随回调本身，参数内的方法仅支持在回调内同步使用。 |
| [TransitionEffects](arkts-arkui-common-comp-transitioneffects-t.md) | 定义所有转场效果。 |
| [TransitionFinishCallback](arkts-arkui-common-comp-transitionfinishcallback-t.md) | 定义组件转场动画结束回调的类型。 |
| [UIContext](arkts-arkui-common-comp-uicontext-t.md) | UIContext |
| [UnifiedData](arkts-arkui-common-comp-unifieddata-t.md) | 拖拽相关的数据。 |
| [UniformDataType](arkts-arkui-common-comp-uniformdatatype-t.md) | 标准化数据类型。 |
| [VisibleAreaChangeCallback](arkts-arkui-common-comp-visibleareachangecallback-t.md) | 组件可见区域变化事件的回调类型。 |
| [VisualEffect](arkts-arkui-common-comp-visualeffect-t.md) | 导入VisualEffect类型对象。 |
| [window](arkts-arkui-common-comp-window-t.md) |  |

<!--Del-->
### 类型（系统接口）

| 名称 | 说明 |
| --- | --- |
| [Blender](arkts-arkui-common-comp-blender-t-sys.md) | Blender |
<!--DelEnd-->

### 枚举

| 名称 | 说明 |
| --- | --- |
| [AccessibilityAction](arkts-arkui-common-comp-accessibilityaction-e.md) | 辅助功能操作类型的枚举 |
| [AccessibilityActionInterceptResult](arkts-arkui-common-comp-accessibilityactioninterceptresult-e.md) | intercept action的枚举 |
| [AccessibilityRoleType](arkts-arkui-common-comp-accessibilityroletype-e.md) | 定义组件的屏幕朗读功能角色类型。 |
| [AccessibilitySamePageMode](arkts-arkui-common-comp-accessibilitysamepagemode-e.md) | 当前跨进程嵌入式显示的组件和宿主应用的同page模式。 |
| [AdaptiveColor](arkts-arkui-common-comp-adaptivecolor-e.md) | 取色模式。 |
| [AnchoredColorMode](arkts-arkui-common-comp-anchoredcolormode-e.md) | 配置组件主题跟随的颜色模式。 |
| [AvailableLayoutArea](arkts-arkui-common-comp-availablelayoutarea-e.md) | 预览图宽高设置为百分比时的参考可布局区域大小。 |
| [BlendApplyType](arkts-arkui-common-comp-blendapplytype-e.md) | 标识如何将指定的混合模式应用于视图的内容。 |
| [BlendMode](arkts-arkui-common-comp-blendmode-e.md) | 混合模式。 |
| [BlurStyle](arkts-arkui-common-comp-blurstyle-e.md) | 模糊样式类型。 |
| [BlurStyleActivePolicy](arkts-arkui-common-comp-blurstyleactivepolicy-e.md) | 定义背景模糊激活策略。 |
| [ChainStyle](arkts-arkui-common-comp-chainstyle-e.md) | 定义链的风格，支持attributeModifier动态设置属性方法。 |
| [ContentClipMode](arkts-arkui-common-comp-contentclipmode-e.md) | 表示滚动容器的内容裁剪模式。 |
| [DismissReason](arkts-arkui-common-comp-dismissreason-e.md) | 关闭原因类型。 |
| [DragBehavior](arkts-arkui-common-comp-dragbehavior-e.md) | 当设置[DragResult](arkts-arkui-common-comp-dragresult-e.md)为DROP_ENABLED后，可设置DragBehavior为复制（COPY）或剪切（MOVE）。当DragBehavior为复制（COPY）时，拖拽对象的角标会显示加号；为剪切（MOVE）时，拖拽对象的角标不会显示加号。DragBehavior用来向开发者描述数据的处理方式是复制（COPY）还是剪切（MOVE），但无法最终决定对数据的实际处理方式。DragBehavior会通过onDragEnd带回给数据拖出方，发起拖拽的一方可通过DragBehavior来区分做出的是复制（COPY）还是剪切（MOVE）数据的不同行为。 |
| [DraggingSizeChangeEffect](arkts-arkui-common-comp-draggingsizechangeeffect-e.md) | 当一个节点上同时设置长按浮起预览（参考bindContextMenu）与拖拽时，使用该字段设置长按浮起预览图与拖拽预览图过渡动效方式。 |
| [DragPreviewMode](arkts-arkui-common-comp-dragpreviewmode-e.md) | 设置拖拽预览图的显示模式。 |
| [DragResult](arkts-arkui-common-comp-dragresult-e.md) | 定义拖拽操作的结果及组件的落入选定状态。 |
| [EffectEdge](arkts-arkui-common-comp-effectedge-e.md) | 表示当前边缘效果要生效的边缘。 |
| [EffectType](arkts-arkui-common-comp-effecttype-e.md) | 效果模板类型的枚举值。效果模板为预设的视觉效果参数配置，包含模糊半径、饱和度、亮度和颜色等参数。 |
| [FinishCallbackType](arkts-arkui-common-comp-finishcallbacktype-e.md) | 动画中定义onFinish回调的类型。 |
| [HapticFeedbackMode](arkts-arkui-common-comp-hapticfeedbackmode-e.md) | 菜单弹出时振动效果。 |
| [HoverModeAreaType](arkts-arkui-common-comp-hovermodeareatype-e.md) | 悬停态显示区域类型。 |
| [KeyboardAvoidMode](arkts-arkui-common-comp-keyboardavoidmode-e.md) | 气泡避让键盘时，避让模式的枚举类型。 |
| [LayoutSafeAreaEdge](arkts-arkui-common-comp-layoutsafeareaedge-e.md) | 扩展安全区域的边缘。 |
| [LayoutSafeAreaType](arkts-arkui-common-comp-layoutsafeareatype-e.md) | 扩展布局安全区域的枚举类型。 |
| [MenuGridPosition](arkts-arkui-common-comp-menugridposition-e.md) | 栅格菜单在菜单中的位置枚举值。 |
| [MenuKeyboardAvoidMode](arkts-arkui-common-comp-menukeyboardavoidmode-e.md) | 菜单避让软键盘的模式。 |
| [MenuPolicy](arkts-arkui-common-comp-menupolicy-e.md) | 菜单弹出的策略。 |
| [MenuPreviewMode](arkts-arkui-common-comp-menupreviewmode-e.md) | 菜单的预览样式。 |
| [ModalMode](arkts-arkui-common-comp-modalmode-e.md) | 子窗菜单的模态模式。 |
| [ModalTransition](arkts-arkui-common-comp-modaltransition-e.md) | 全屏模态转场方式枚举类型，用于设置全屏模态转场类型。 |
| [OutlineStyle](arkts-arkui-common-comp-outlinestyle-e.md) | 外描边样式。 |
| [PreDragStatus](arkts-arkui-common-comp-predragstatus-e.md) | 定义拖拽手势触发前的各阶段状态。 |
| [PreviewScaleMode](arkts-arkui-common-comp-previewscalemode-e.md) | 预览图的缩放方式。 |
| [RepeatMode](arkts-arkui-common-comp-repeatmode-e.md) | 用于设置被切割的图片在边框上的重复方式。 |
| [ReusableMemOptStrategy](arkts-arkui-common-comp-reusablememoptstrategy-e.md) | 可复用自定义组件内存优化策略枚举。 |
| [SafeAreaEdge](arkts-arkui-common-comp-safeareaedge-e.md) | 扩展安全区域的边缘。 |
| [SafeAreaType](arkts-arkui-common-comp-safeareatype-e.md) | 扩展安全区域的枚举类型。 |
| [ScrollSizeMode](arkts-arkui-common-comp-scrollsizemode-e.md) | 半模态面板上下滑动时的内容更新方式。 |
| [ShadowStyle](arkts-arkui-common-comp-shadowstyle-e.md) | 组件阴影效果。 |
| [ShadowType](arkts-arkui-common-comp-shadowtype-e.md) | 阴影类型。 |
| [SheetKeyboardAvoidMode](arkts-arkui-common-comp-sheetkeyboardavoidmode-e.md) | 半模态激活输入法时对软键盘的避让方式。 |
| [SheetMode](arkts-arkui-common-comp-sheetmode-e.md) | 半模态的显示层级模式。 |
| [SheetSize](arkts-arkui-common-comp-sheetsize-e.md) | 指定半模态的高度。 |
| [SheetTitleBarHoverMode](arkts-arkui-common-comp-sheettitlebarhovermode-e.md) | 标题栏悬浮模式枚举。 |
| [SheetType](arkts-arkui-common-comp-sheettype-e.md) | 半模态弹窗的样式。 |
| [SourceTool](arkts-arkui-common-comp-sourcetool-e.md) | 定义输入源对应的工具类型。 |
| [SourceType](arkts-arkui-common-comp-sourcetype-e.md) | 定义输入源对应的设备类型。 |
| [SystemProperties](arkts-arkui-common-comp-systemproperties-e.md) | 定义系统环境变量枚举值 |
| [ThemeColorMode](arkts-arkui-common-comp-themecolormode-e.md) | 设置颜色模式。 |
| [TouchTestStrategy](arkts-arkui-common-comp-touchteststrategy-e.md) | 事件派发策略。 |
| [TransitionEdge](arkts-arkui-common-comp-transitionedge-e.md) | 转场边缘类型。 |

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [DistortionMode](arkts-arkui-common-comp-distortionmode-e-sys.md) | 非线性形变动画模式的枚举。 |
| [DragAnimationType](arkts-arkui-common-comp-draganimationtype-e-sys.md) | 拖拽动画类型。 |
| [EdgeLightMode](arkts-arkui-common-comp-edgelightmode-e-sys.md) | 边缘光效动画模式枚举。 |
| [SafeAreaInsetAlignment](arkts-arkui-common-comp-safeareainsetalignment-e-sys.md) | 沿边方向的内容对齐方式。上、下边沿水平方向对齐；起始边、结束边沿垂直方向对齐。 |
| [SheetTitleBarBackgroundBlur](arkts-arkui-common-comp-sheettitlebarbackgroundblur-e-sys.md) | 标题栏背景模糊样式枚举。 |
| [SpatialPositionMode](arkts-arkui-common-comp-spatialpositionmode-e-sys.md) | 空间位置模式。表示角点位置使用的坐标系。 |
| [TransitionHierarchyStrategy](arkts-arkui-common-comp-transitionhierarchystrategy-e-sys.md) | 共享元素动画过程中in/out组件层级位置移动策略枚举。 |
<!--DelEnd-->
