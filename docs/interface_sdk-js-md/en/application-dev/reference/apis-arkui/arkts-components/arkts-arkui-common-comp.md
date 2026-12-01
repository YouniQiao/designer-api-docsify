# Common

Common for ide.

## Common

```TypeScript
Common()
```

Constructor

**Since:** 7

**Model restriction:** This API can be used in both the stage model and FA model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-CommonInterface-(): CommonAttribute--><!--Device-CommonInterface-(): CommonAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## Summary

### Decorators

| Name | Description |
| --- | --- |
| [@AnimatableExtend](arkts-arkui-common-comp-animatableextend-d.md#animatableextend) | The @AnimatableExtend decorator is used to customize animatable property methods. Functions defined within this decorator are called on a frame-by-frame basis during the animation process until the animation ends. |
| [@BuilderParam](arkts-arkui-common-comp-builderparam-d.md#builderparam) | **\@BuilderParam** is used to decorate variables that point to [\@Builder](arkts-arkui-common-comp-con.md#builder) functions, enabling a custom component to receive externally passed **\@Builder** functions for custom rendering of UI content. It is suitable for scenarios where the parent component's UI building logic needs to be passed to a child component to achieve dynamic customization of component content. |
| [@Component](arkts-arkui-common-comp-component-d.md#component) | The **@Component** decorator can decorate a struct declared with the **struct** keyword. A struct decorated by **@Component** gains componentization capabilities, enabling UI encapsulation and reuse. It is suitable for scenarios such as building reusable custom components and splitting complex UIs. The **build** method must be implemented to describe the UI. A struct can be decorated by only one **@Component**. |
| [@ComponentV2](arkts-arkui-common-comp-componentv2-d.md#componentv2) | **@ComponentV2** is primarily used with state management V2. Compared with [@Component](../../../ui/state-management/arkts-create-custom-components.md), **@ComponentV2** supports deep observation and deep listening of objects. The decorator is highly easy to use and extensible, and is suitable for scenarios requiring deep observation of nested object states. Unless otherwise specified, custom components decorated with **@ComponentV2** behave the same as those decorated with **@Component**. |
| [@Computed](arkts-arkui-common-comp-computed-d.md#computed) | **@Computed** is a method decorator used in [State Management V2](../../../ui/state-management/arkts-state-management-overview.md) to decorate a **getter** method, turning it into a computed property. Its return value is cached and recalculated only when the dependent source data changes, reducing the overhead of repeated computation. |
| [@Concurrent](arkts-arkui-common-comp-concurrent-d.md#concurrent) | Defining Concurrent MethodDecorator |
| [@Consume](arkts-arkui-common-comp-consume-d.md#consume) | [@Provide](arkts-arkui-common-comp-provide-d.md#provide) and **\@Consume** are used together for [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to implement two-way synchronization across component levels. This is applicable to scenarios where states need to be shared among multiple layers of nested components. It simplifies the communication logic between components by avoiding the complexity of layer-by-layer data transfer. As a data consumer, the variable decorated with **\@Consume** establishes a bidirectional binding relationship with the variable decorated with **\@Provide** through an alias or variable name. When a variable decorated with **\@Provide** or **\@Consume** changes, the change is automatically synchronized to the other party. An alias is preferred for matching. If no alias is set, a variable name is used for matching. |
| [@Consumer](arkts-arkui-common-comp-consumer-d.md#consumer) | Decorates a data consumer to obtain data from a data source. It is used together with **\@Provider** in state management V2 to implement bidirectional data synchronization across component levels. If the variable decorated with **\@Consumer** does not find the variable decorated with **\@Provider** with the matching alias in the component tree, it uses its own initial value and does not perform data synchronization. |
| [@CustomDialog](arkts-arkui-common-comp-customdialog-d.md#customdialog) | Defining CustomDialog ClassDecorator |
| [@CustomEnv](arkts-arkui-common-comp-customenv-d.md#customenv) | This component is used to obtain custom environment variables. |
| [@Entry](arkts-arkui-common-comp-entry-d.md#entry) | A custom component decorated by \@Entry serves as the entry to a UI page and is identified by the framework as the root component of the page. It is suitable for building standalone UI pages. |
| [@Env](arkts-arkui-common-comp-env-d.md#env) | The **\@Env** decorator is used to obtain system environment variables, helping you sense system environment changes and dynamically adjust the UI display. |
| [@Event](arkts-arkui-common-comp-event-d.md#event) | **\@Event** decorates a callback function, which is used as the output of a custom component in [state management V2](../../../ui/state-management/arkts-state-management-overview.md). **\@Event** is usually used together with [@Param](arkts-arkui-common-comp-param-d.md#param). **\@Param** transfers data from a parent component to its child component. **\@Event** defines the callback for the child component to transfer messages to the parent component, which is applicable to scenarios where the parent component state change or event processing needs to be triggered in the child component. |
| [@Extend](arkts-arkui-common-comp-extend-d.md#extend) | The @Extend decorator is used to extend the styles of specified components. It supports defining multiple style attributes in a unified manner within the decorated function, and enables flexible style reuse through parameter passing. This is suitable for scenarios where the same styles need to be applied to multiple components, reducing style code duplication. |
| [@Link](arkts-arkui-common-comp-link-d.md#link) | **\@Link** is used for [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to receive the reference of the state variable passed by the parent component and establish two-way data binding between the parent and child components. It is applicable to scenarios where the parent component's state needs to be directly changed in the child component and the communication between the parent and child components needs to be simplified. |
| [@Local](arkts-arkui-common-comp-local-d.md#local) | **\@Local** is used in [state management V2](../../../ui/state-management/arkts-state-management-overview.md) to represent the internal state of components, enabling the observation of variables within custom components. It is applicable to scenarios where partial states (such as counters and switch states) need to be maintained and observed within custom components. Using **\@Local** can simplify the internal state management logic of components. When the state changes, the UI is automatically refreshed without manual management. |
| [@LocalBuilder](arkts-arkui-common-comp-localbuilder-d.md#localbuilder) | \@LocalBuilder provides the same functionality as the local \@Builder, and can better determine the parent-child relationships of components and state management than the local \@Builder. It is applicable to scenarios where the parent-child relationships of components need to be maintained in custom build functions and state management synchronization needs to be kept. |
| [@LocalStorageLink](arkts-arkui-common-comp-localstoragelink-d.md#localstoragelink) | **\@LocalStorageLink** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to establish bidirectional data synchronization with the property corresponding to the specified key in [LocalStorage](../arkts-apis/arkts-arkui-localstorage-c.md). When either the variable decorated by **\@LocalStorageLink** or the corresponding property in LocalStorage changes, the change will be synchronized to the other party. This is applicable to scenarios where the UI state needs to be shared among multiple components and data needs to be synchronized with LocalStorage in real time. It can avoid layer-by-layer data transfer and ensure cross-component data consistency. |
| [@LocalStorageProp](arkts-arkui-common-comp-localstorageprop-d.md#localstorageprop) | **\@LocalStorageProp** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to establish unidirectional data synchronization with the property corresponding to the specified key in [LocalStorage](../arkts-apis/arkts-arkui-localstorage-c.md). After the establishment, changes to the property value in LocalStorage will be synchronized to the variable decorated with **\@LocalStorageProp**, but changes to the variable decorated with **\@LocalStorageProp** will not be synchronized back to LocalStorage. This is applicable to scenarios where LocalStorage needs to be shared among multiple components and only unidirectional data flow is required, avoiding unnecessary data writeback. |
| [@Monitor](arkts-arkui-common-comp-monitor-d.md#monitor) | **\@Monitor** is used in [state management V2](../../../ui/state-management/arkts-state-management-overview.md) to listen for changes to state variables, so that the state variables support deep listening. It is applicable to scenarios where custom logic (such as data synchronization, UI refresh, and log recording) needs to be executed when state variables or their nested properties change. Compared with [@Watch](arkts-arkui-common-comp-watch-d.md#watch) in [state management V1](../../../ui/state-management/arkts-state-management-overview.md), **\@Monitor** supports deep listening to changes in nested object properties. Since API version 26.0.0, **\@Monitor** also supports wildcard characters, allowing for more flexible matching of variable paths. |
| [@ObjectLink](arkts-arkui-common-comp-objectlink-d.md#objectlink) | **\@ObjectLink** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to receive instances of classes decorated with [@Observed](arkts-arkui-common-comp-observed-d.md#observed) and establish two-way data binding with the data source in the parent component. It is applicable to scenarios where nested class properties are independently observed and listened to in child components to trigger UI updates. |
| [@Observed](arkts-arkui-common-comp-observed-d.md#observed) | **\@Observed** is a class decorator used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to observe property changes of nested class objects. |
| [@ObservedV2](arkts-arkui-common-comp-observedv2-d.md#observedv2) | **\@ObservedV2** is a class decorator used in [state management V2](../../../ui/state-management/arkts-state-management-overview.md). **\@ObservedV2** is used together with [@Trace](arkts-arkui-common-comp-trace-d.md#trace) to decorate classes and class properties, enhancing the observation capability for decorated classes and properties. Compared with [@Observed](arkts-arkui-common-comp-observed-d.md#observed) in [state management V1](../../../ui/state-management/arkts-state-management-overview.md), **\@ObservedV2** provides more fine-grained, property-level in-depth observation capabilities. It is suitable for scenarios where changes in nested object properties need to be precisely tracked to drive UI updates, effectively improving the performance and flexibility of state management. |
| [@Once](arkts-arkui-common-comp-once-d.md#once) | **\@Once** is an auxiliary decorator used in [State Management V2](../../../ui/state-management/arkts-state-management-overview.md). It must be used together with [@Param](arkts-arkui-common-comp-param-d.md#param) and is applicable to scenarios where data is initialized from an external source only once without accepting subsequent synchronization changes. If **\@Once** is not used together with **\@Param**, an error will be reported during compilation when **\@Once** is used independently. |
| [@Param](arkts-arkui-common-comp-param-d.md#param) | ** |
| [@Preview](arkts-arkui-common-comp-preview-d.md#preview) | The @Preview decorator decorates custom components for preview. |
| [@Prop](arkts-arkui-common-comp-prop-d.md#prop) | **@Prop** is used for [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to receive values passed from external sources and establish a one-way synchronization relationship with parent components. When the state variables decorated with [@State](arkts-arkui-common-comp-state-d.md#state) in the parent component change, the changes are synchronously updated to the corresponding **@Prop** decorated variables in the child component, triggering the child component to re-render. **@Prop** uses a unidirectional data flow mechanism. Changes to **@Prop** decorated variables in child components take effect only within the child components and are not synchronized back to the parent component. This is applicable when child components need to respond to state changes of parent components but do not need to modify the parent component's state reversely. |
| [@Provide](arkts-arkui-common-comp-provide-d.md#provide) | **@Provide** and [@Consume](arkts-arkui-common-comp-consume-d.md#consume) are used together for [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to implement two-way synchronization across component levels. This is applicable to scenarios where state data needs to be transferred across multiple component levels to avoid layer-by-layer transfer. It can solve the problem of complex state transfer when there are many component levels. Variables decorated with **@Provide** are used as data sources. Bidirectional binding relationships are established between the data sources and variables decorated with **@Consume** through aliases or variable names. When a variable decorated with **@Provide** or **@Consume** changes, the change is automatically synchronized to the other party. |
| [@Provider](arkts-arkui-common-comp-provider-d.md#provider) | **@Provider** and [@Consumer](arkts-arkui-common-comp-consumer-d.md#consumer) are used together in [state management V2](../../../ui/state-management/arkts-state-management-overview.md) to implement bidirectional data synchronization across component levels. **@Provider** decorates a data provider to provide data for child components. It is applicable to scenarios where state data needs to be shared across multiple layers of components (with deep component layers) to avoid layer-by-layer data transfer. This simplifies the state management process and reduces the coupling between components. |
| [@Require](arkts-arkui-common-comp-require-d.md#require) | The **\@Require** decorator validates whether [\@Prop](../../../ui/state-management/arkts-prop.md), [\@State](../../../ui/state-management/arkts-state.md), [\@Provide](../../../ui/state-management/arkts-provide-and-consume.md), [\@BuilderParam](../../../ui/state-management/arkts-builderparam.md), [\@Param](../../../ui/state-management/arkts-new-param.md), and regular variables (variables not decorated by any state decorator) require constructor input parameters. When a variable is decorated with **\@Require**, the parent component must pass the corresponding parameter when constructing the child component. Otherwise, a compile-time error is reported, thereby preventing runtime exceptions caused by missing parameters. This decorator is suitable for scenarios where mandatory parameters of a custom component must be properly initialized. |
| [@Reusable](arkts-arkui-common-comp-reusable-d.md#reusable) | To reduce the performance overhead caused by repeatedly creating and destroying custom components, you can use \@Reusable to decorate custom components decorated by \@Component, thereby implementing component reuse. \@Reusable supports identifying different types of reusable components through **reuseId**, provides the **aboutToReuse** callback to receive reuse parameters, and supports configuring memory optimization policies. This decorator is applicable to scenarios that require repeatedly creating and destroying components, such as list scrolling and frequent switching of component display and hiding. |
| [@ReusableV2](arkts-arkui-common-comp-reusablev2-d.md#reusablev2) | To reduce the performance overhead caused by repeatedly creating and destroying custom components, developers can use the **@ReusableV2** decorator on custom components decorated by [@ComponentV2](arkts-arkui-common-comp-componentv2-d.md#componentv2) to achieve component reuse. This is applicable to scenarios where components need to be repeatedly created and destroyed, such as list scrolling and frequent toggling of component visibility, and supports configuring memory optimization strategies through parameters. |
| [@Sendable](arkts-arkui-common-comp-sendable-d.md#sendable) | Defining Sendable ClassDecorator The Sendable decorator can be used only for classes. A class with this decorator is marked as sendable, and the class object can be shared globally. Since 12, the Sendable decorator can be used for function and typeAlias also. A function with this decorator is marked as sendable, and the function can be an shareable property of sendable-class object. A typeAlias with this decorator is marked as sendable, and the typeAlias can be used to declare properties, variables, and arguments that need to be assigned with sendable-function. |
| [@State](arkts-arkui-common-comp-state-d.md#state) | **@State** is used for [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to convert common variables within a custom component into state variables. When the state variables change, the UI in the component is re-rendered. It is applicable to scenarios where mutable states need to be managed within a component. |
| [@StorageLink](arkts-arkui-common-comp-storagelink-d.md#storagelink) | **@StorageLink** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to establish bidirectional data synchronization with the property of a specified key in [AppStorage](../arkts-apis/arkts-arkui-appstorage-c.md). When the variable decorated with **@StorageLink** changes, the change is synchronized to the property corresponding to the key in AppStorage. When the property corresponding to the key in AppStorage changes, the change is also synchronized back to the variable decorated with **@StorageLink**. It is applicable to scenarios where the global state of AppStorage needs to be shared across pages and abilities and bidirectional data synchronization with AppStorage is required. It can avoid layer-by-layer state data transfer to ensure data consistency. |
| [@StorageProp](arkts-arkui-common-comp-storageprop-d.md#storageprop) | **@StorageProp** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to establish unidirectional data synchronization with the corresponding property in [AppStorage](../arkts-apis/arkts-arkui-appstorage-c.md). The changes of the corresponding property in AppStorage are synchronized to the variable decorated with **@StorageProp**, but the changes of the variable decorated with **@StorageProp** will not be synchronized back to AppStorage. It is applicable to scenarios where the global state changes of AppStorage need to be detected across pages and abilities and only unidirectional data flow is required. This can avoid unnecessary data writeback. |
| [@SyncMonitor](arkts-arkui-common-comp-syncmonitor-d.md#syncmonitor) | \@SyncMonitor is used for state management V2 to synchronously listen to the changes of state variables, enabling deep listening for state variables. It is applicable to scenarios where precise listening to deep state changes, such as changes in nested object properties and in elements in an array, is required. This addresses the issue that traditional listening methods cannot detect changes in deep-level properties, thereby improving the accuracy of state management and development efficiency. |
| [@Trace](arkts-arkui-common-comp-trace-d.md#trace) | **@Trace** is a property decorator used in [state management V2](../../../ui/state-management/arkts-state-management-overview.md). [@ObservedV2](arkts-arkui-common-comp-observedv2-d.md#observedv2) and **@Trace** are used together to decorate classes and class properties, enhancing the observation capability for decorated classes and properties. That is, they can recursively observe changes in property values of nested objects and trigger automatic UI refresh. They are applicable to scenarios where precise observation and management of class property changes are required. |
| [@Track](arkts-arkui-common-comp-track-d.md#track) | **@Track** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to implement property-level precise observation by decorating specified properties of a class object. When a property decorated with **@Track** changes, the system updates only the UI components that depend on that property, thereby reducing unnecessary UI re-rendering. It is applicable to scenarios where a class object contains many properties and redundant UI refreshes need to be reduced to optimize rendering performance. |
| [@Watch](arkts-arkui-common-comp-watch-d.md#watch) | **\@Watch** is used in [state management V1](../../../ui/state-management/arkts-state-management-overview.md) to listen for changes to state variables and trigger specified callback functions when the variables change. It applies to scenarios where linked logic, data synchronization, or derived value calculation needs to be automatically executed when a state variable changes. |

### Classes

| Name | Description |
| --- | --- |
| [BaseCustomComponent](arkts-arkui-common-comp-basecustomcomponent-c.md) | Custom Component base class and it is migrated from class CustomComponent. |
| [ChildrenMainSize](arkts-arkui-common-comp-childrenmainsize-c.md) | Provides the size information of the child components of the **List** or **ListItemGroup** component along the main axis. This object only supports one-to-one binding to the **List** or **ListItemGroup** component. |
| [CommonMethod](arkts-arkui-common-comp-commonmethod-c.md) | CommonMethod. |
| [CommonShapeMethod](arkts-arkui-common-comp-commonshapemethod-c.md) | CommonShapeMethod |
| [ContentTransitionEffect](arkts-arkui-common-comp-contenttransitioneffect-c.md) | Defines the content transition effect. |
| [CustomComponent](arkts-arkui-common-comp-customcomponent-c.md) | Custom Component |
| [CustomComponentV2](arkts-arkui-common-comp-customcomponentv2-c.md) | Custom ComponentV2 |
| [CustomEnvKey](arkts-arkui-common-comp-customenvkey-c.md) | Defines the type of the key for a custom environment variable. |
| [DrawModifier](arkts-arkui-common-comp-drawmodifier-c.md) | DrawModifier can set the drawing methods of the mask layer (drawOverlay<sup>23+</sup>), foreground (drawForeground<sup>20+</sup>), content foreground (drawFront), content (drawContent), and content background (drawBehind), and also provides the [invalidate](arkts-arkui-common-comp-drawmodifier-c.md#invalidate) method to actively trigger redrawing. Each DrawModifier instance can be set to only one component, and repeated setting is prohibited. |
| [DynamicNode](arkts-arkui-common-comp-dynamicnode-c.md) | Define DynamicNode. |
| [LayoutPolicy](arkts-arkui-common-comp-layoutpolicy-c.md) | Layout policy for the width and height of a component. It provides three layout policy options: **matchParent**, **wrapContent**, and **fixAtIdealSize**, which are respectively used for scenarios where the component adapts to the parent component layout, adapts to the content but does not exceed the parent component size, and adapts to the content and may exceed the parent component size. |
| [MutableBuilder](arkts-arkui-common-comp-mutablebuilder-c.md) | `MutableBuilder` inherits from [WrappedBuilder](arkts-arkui-common-comp-wrappedbuilder-c.md) and is used to wrap a [global `@Builder`](../../../ui/state-management/arkts-builder.md) function and to support switching the build function at runtime. When you need to dynamically replace the content of a global `@Builder` function based on state or conditions, it is recommended that you use the [mutableBuilder](../../../ui/state-management/arkts-mutableBuilder.md) function to create a `MutableBuilder` object. Its `builder` attribute method can be called only inside the `build` function of a custom component or a function decorated by `@Builder`. |
| [ProgressMask](arkts-arkui-common-comp-progressmask-c.md) | Sets the progress, maximum value, and color for a mask. |
| [RawInputEventWrapper](arkts-arkui-common-comp-rawinputeventwrapper-c.md) | Raw input event wrapper class. |
| [ReadonlyEnvKey](arkts-arkui-common-comp-readonlyenvkey-c.md) | Defines the set of read-only system environment variable keys, which are used to obtain the corresponding system environment variables through the **\@Env** decorator. |
| [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md) | Defines a read-only system environment variable key, which inherits from [SystemEnvKey<T>](arkts-arkui-common-comp-systemenvkey-c.md). |
| [ScrollableCommonMethod](arkts-arkui-common-comp-scrollablecommonmethod-c.md) | CommonScrollableMethod |
| [ScrollResult](arkts-arkui-common-comp-scrollresult-c.md) | Implements a return value object of the [OnWillScrollCallback](arkts-arkui-common-comp-onwillscrollcallback-t.md) callback. |
| [SystemEnvKey](arkts-arkui-common-comp-systemenvkey-c.md) | Defines the type corresponding to the system environment variable key. |
| [TextContentControllerBase](arkts-arkui-common-comp-textcontentcontrollerbase-c.md) | Represents the base controller for **TextInput**, **TextArea**, and **Search** components. |
| [TouchPadEvent](arkts-arkui-common-comp-touchpadevent-c.md) | Describes a raw touchpad event. The event is independent of touch, mouse, axis, and system gesture events. |
| [TouchResult](arkts-arkui-common-comp-touchresult-c.md) | Defines the custom event dispatch result. You can influence event dispatch by returning specific results. |
| [TouchTestInfo](arkts-arkui-common-comp-touchtestinfo-c.md) | Provides information about the coordinate system, ID, and size of the component where the current touch point is located. |
| [TransitionEffect](arkts-arkui-common-comp-transitioneffect-c.md) | Defines the transition effect by using the provided APIs, as listed below. |
| [WrappedBuilder](arkts-arkui-common-comp-wrappedbuilder-c.md) | `WrappedBuilder` is a wrapper class for `@Builder` functions. It is used to encapsulate a global `@Builder` function and its parameters to implement pass-by-reference and dynamic invocation. |
| [WritableEnvKey](arkts-arkui-common-comp-writableenvkey-c.md) | Defines the set of writable system environment variable keys, which are used to obtain the corresponding system environment variables through the **\@Env** decorator. You can use the env method in [WithEnv](arkts-arkui-withenv-comp-attribute.md#withenv) to set local environment variable values to affect the rendering of descendant components. For details, see [Example 2: Setting Local Layout Direction](arkts-arkui-withenv-comp-attribute.md#withenv). |
| [WritableSystemEnvKey](arkts-arkui-common-comp-writablesystemenvkey-c.md) | Defines a writable system environment variable key, which inherits from [SystemEnvKey<T>](arkts-arkui-common-comp-systemenvkey-c.md). |

<!--Del-->
### Classes(System API)

| Name | Description |
| --- | --- |
| [View](arkts-arkui-common-comp-view-c-sys.md) | View |
<!--DelEnd-->

### Interfaces

| Name | Description |
| --- | --- |
| [AccessibilityHoverEvent](arkts-arkui-common-comp-accessibilityhoverevent-i.md) | The accessibility hover action triggers this method invocation. |
| [AlignRuleOption](arkts-arkui-common-comp-alignruleoption-i.md) | Defines the align rule options of relative container. |
| [AnimatableArithmetic](arkts-arkui-common-comp-animatablearithmetic-i.md) | The **AnimatableArithmetic** API defines animation calculation rules for non-number data types. To animate non-number data (such as arrays, structs, and colors), you need to implement the addition, subtraction, multiplication, and equality checking functions in the **AnimatableArithmetic\<T\>** API. This enables the data to participate in animation interpolation calculations and to detect whether the data has changed. In other words, the non-number data is defined as types that implement the **AnimatableArithmetic\<T\>** API. |
| [AnimateParam](arkts-arkui-common-comp-animateparam-i.md) | Defines parameters related to animation effects. |
| [AreaChangeOptions](arkts-arkui-common-comp-areachangeoptions-i.md) | Parameters related to area change. |
| [AttributeModifier](arkts-arkui-common-comp-attributemodifier-i.md) | You need a custom class to implement the **AttributeModifier** API. |
| [AxisEvent](arkts-arkui-common-comp-axisevent-i.md) | Describes the axis event object. Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [BackgroundBlurStyleOptions](arkts-arkui-common-comp-backgroundblurstyleoptions-i.md) | Defines the options of backgroundBlurStyle |
| [BackgroundBrightnessOptions](arkts-arkui-common-comp-backgroundbrightnessoptions-i.md) | Provides background brightness options. |
| [BackgroundEffectOptions](arkts-arkui-common-comp-backgroundeffectoptions-i.md) | Defines the options of BackgroundEffect |
| [BackgroundImageOptions](arkts-arkui-common-comp-backgroundimageoptions-i.md) | Define the options for background image. |
| [BackgroundOptions](arkts-arkui-common-comp-backgroundoptions-i.md) | Defines background options. |
| [BaseEvent](arkts-arkui-common-comp-baseevent-i.md) | Basic event type. |
| [BindOptions](arkts-arkui-common-comp-bindoptions-i.md) | Overlay module options |
| [BlurOptions](arkts-arkui-common-comp-bluroptions-i.md) | Grayscale blur parameters. |
| [BlurStyleOptions](arkts-arkui-common-comp-blurstyleoptions-i.md) | Defines the options of blurStyle |
| [BorderImageOption](arkts-arkui-common-comp-borderimageoption-i.md) | Border image option |
| [BuilderDecoratorConfig](arkts-arkui-common-comp-builderdecoratorconfig-i.md) | Defining BuilderDecoratorConfig interface |
| [Callback](arkts-arkui-common-comp-callback-i.md) | Defines the basic callback. |
| [CaretOffset](arkts-arkui-common-comp-caretoffset-i.md) | Describes the position of the caret relative to the text box. |
| [ClickEffect](arkts-arkui-common-comp-clickeffect-i.md) | Defines the click effect. |
| [ClickEvent](arkts-arkui-common-comp-clickevent-i.md) | Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [CommonConfiguration](arkts-arkui-common-comp-commonconfiguration-i.md) | You need a custom class to implement the **ContentModifier** API. |
| [ComponentOptions](arkts-arkui-common-comp-componentoptions-i.md) | Defines parameters of a custom component, which is used to configure whether to support component freezing and the global reuse pool. They apply to scenarios where the performance of custom components needs to be optimized and the component reuse efficiency needs to be improved. |
| [Configuration](arkts-arkui-common-comp-configuration-i.md) | Defines the data type of the interface restriction. |
| [ContentCoverOptions](arkts-arkui-common-comp-contentcoveroptions-i.md) | Inherited from [BindOptions](arkts-arkui-common-comp-bindoptions-i.md). |
| [ContentModifier](arkts-arkui-common-comp-contentmodifier-i.md) | Defines the content modifier. |
| [ContextMenuAnimationOptions](arkts-arkui-common-comp-contextmenuanimationoptions-i.md) | Defines the style for displaying a long-press preview. |
| [ContextMenuOptions](arkts-arkui-common-comp-contextmenuoptions-i.md) | Configures menu item information. |
| [CrownEvent](arkts-arkui-common-comp-crownevent-i.md) | Defines a data structure for the crown event received by a component. It includes the timestamp, angular velocity, rotation angle, crown action, and event propagation disabling. |
| [CustomPopupOptions](arkts-arkui-common-comp-custompopupoptions-i.md) | Provides information for displaying a custom popup. |
| [DateRange](arkts-arkui-common-comp-daterange-i.md) | Defines a range of dates. |
| [DismissContentCoverAction](arkts-arkui-common-comp-dismisscontentcoveraction-i.md) | Component content cover dismiss |
| [DismissPopupAction](arkts-arkui-common-comp-dismisspopupaction-i.md) | Provides information about the dismissal of the popup. |
| [DismissSheetAction](arkts-arkui-common-comp-dismisssheetaction-i.md) | Component sheet dismiss |
| [DragEvent](arkts-arkui-common-comp-dragevent-i.md) | A **DragEvent** object contains information about the current drag operation. It provides APIs for obtaining drag coordinates, data, results, preview information, velocity, display information, and drag source information. |
| [DragInteractionOptions](arkts-arkui-common-comp-draginteractionoptions-i.md) | Interaction behavior for the floating preview image |
| [DragItemInfo](arkts-arkui-common-comp-dragiteminfo-i.md) | Defines the information about the drag item during a drag process, including the preview image, custom builder, and additional information about the dragged item. |
| [DragPreviewOptions](arkts-arkui-common-comp-dragpreviewoptions-i.md) | Preview image processing mode and badge count during dragging. |
| [DropOptions](arkts-arkui-common-comp-dropoptions-i.md) | Sets parameters for the drop process. |
| [EdgeEffectOptions](arkts-arkui-common-comp-edgeeffectoptions-i.md) | Implements an object used to configure the [edgeEffect](arkts-arkui-common-comp-scrollablecommonmethod-c.md#edgeeffect) attribute. |
| [EditModeOptions](arkts-arkui-common-comp-editmodeoptions-i.md) | Sets attributes of the **List** or **Grid** component in edit mode. |
| [EntryOptions](arkts-arkui-common-comp-entryoptions-i.md) | Page entry configuration options, used to configure parameters such as the route name, state storage, and shared storage when decorating a page with @Entry. |
| [EventTarget](arkts-arkui-common-comp-eventtarget-i.md) | Defines the type of the **target** parameter in [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [ExpectedFrameRateRange](arkts-arkui-common-comp-expectedframeraterange-i.md) | Sets the expected frame rate range for an animation. |
| [FadingEdgeOptions](arkts-arkui-common-comp-fadingedgeoptions-i.md) | Implements an object used to configure the [fadingEdge](arkts-arkui-common-comp-scrollablecommonmethod-c.md#fadingedge) attribute. |
| [FocusAxisEvent](arkts-arkui-common-comp-focusaxisevent-i.md) | Describes the focus axis event object. Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [FocusMovement](arkts-arkui-common-comp-focusmovement-i.md) | Sets the target component for focus movement based on key presses. If it is not specified, the default focus movement logic applies. |
| [ForegroundBlurStyleOptions](arkts-arkui-common-comp-foregroundblurstyleoptions-i.md) | Defines the options of ForegroundBlurStyle |
| [ForegroundEffectOptions](arkts-arkui-common-comp-foregroundeffectoptions-i.md) | Describes the foreground effect. |
| [GeometryInfo](arkts-arkui-common-comp-geometryinfo-i.md) | Provides layout information of the parent component (a custom component). Inherits from [SizeResult](arkts-arkui-common-comp-sizeresult-i.md). In the **onMeasureSize** and **onPlaceChildren** methods, the **GeometryInfo** object can be obtained through the **selfLayoutInfo** parameter. It contains the border width, margin, and padding information of the parent component, which developers need to consider when calculating the layout of child components. |
| [GeometryTransitionOptions](arkts-arkui-common-comp-geometrytransitionoptions-i.md) | Defines the options of geometry transition. |
| [GestureModifier](arkts-arkui-common-comp-gesturemodifier-i.md) | **GestureModifier** is used to encapsulate the logic for dynamically setting component gestures. Developers need to customize a class to implement the **GestureModifier** interface and set or switch the gestures bound to a component in **applyGesture** as required. |
| [HistoricalPoint](arkts-arkui-common-comp-historicalpoint-i.md) | Provides historical touch point information. |
| [HorizontalAlignParam](arkts-arkui-common-comp-horizontalalignparam-i.md) | Defines the alignment rule for child components in a relative layout component in the horizontal direction. |
| [HoverEvent](arkts-arkui-common-comp-hoverevent-i.md) | Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [ICurve](arkts-arkui-common-comp-icurve-i.md) | Interface for curve object. |
| [IMonitor](arkts-arkui-common-comp-imonitor-i.md) | When the monitored state variable changes, the state management framework will call the registered function and pass the change information of the **IMonitor** type. |
| [IMonitorValue](arkts-arkui-common-comp-imonitorvalue-i.md) | Provides the specific information about the state variable changes monitored by **\@Monitor**, obtained through the **value** API of **IMonitor**. **T** is the state variable type. |
| [InputCounterOptions](arkts-arkui-common-comp-inputcounteroptions-i.md) | Provides configuration options for the character counter. |
| [InputEventInterceptResult](arkts-arkui-common-comp-inputeventinterceptresult-i.md) | Input event interception result interface, used by the listener callback [InputEventListener](arkts-arkui-common-comp-inputeventlistener-t.md) to return the interception decision. |
| [InputEventMonitor](arkts-arkui-common-comp-inputeventmonitor-i.md) | Input event monitor identity object. |
| [InvertOptions](arkts-arkui-common-comp-invertoptions-i.md) | Describes the options for inverting the foreground color. |
| [ItemDragEventHandler](arkts-arkui-common-comp-itemdrageventhandler-i.md) | Defines callbacks for drag events on a data source, allowing you to respond to different drag operations. |
| [ItemDragInfo](arkts-arkui-common-comp-itemdraginfo-i.md) | ItemDragInfo object description |
| [KeyEvent](arkts-arkui-common-comp-keyevent-i.md) | KeyEvent object description. |
| [KeyframeAnimateParam](arkts-arkui-common-comp-keyframeanimateparam-i.md) | Provides animation configuration options. |
| [KeyframeState](arkts-arkui-common-comp-keyframestate-i.md) | Provides keyframe configuration options. |
| [Layoutable](arkts-arkui-common-comp-layoutable-i.md) | Provides layout information of a child component. The **Layoutable** object is created and passed in by the ArkUI framework when **onPlaceChildren** is called. It contains the measurement result and unique identifier of the child component. Developers set the position of the child component through the **layout** method of **Layoutable**, and obtain the margin information of the child component through the **getMargin**, **getPadding**, and **getBorderWidth** methods for precise layout calculation. |
| [LinearGradient](arkts-arkui-common-comp-lineargradient-i.md) | Linear Gradient Interface |
| [LinearGradientBlurOptions](arkts-arkui-common-comp-lineargradientbluroptions-i.md) | Linear Gradient Blur Interface |
| [LinearGradientOptions](arkts-arkui-common-comp-lineargradientoptions-i.md) | Defines the linear gradient parameters. |
| [LocalizedAlignRuleOptions](arkts-arkui-common-comp-localizedalignruleoptions-i.md) | Defines the Localized align rule options of relative container. |
| [LocalizedHorizontalAlignParam](arkts-arkui-common-comp-localizedhorizontalalignparam-i.md) | Defines the localized horizontal align param of relative container. |
| [LocalizedVerticalAlignParam](arkts-arkui-common-comp-localizedverticalalignparam-i.md) | Defines the localized vertical align param of relative container. |
| [Measurable](arkts-arkui-common-comp-measurable-i.md) | Provides measurement information of a child component. The **Measurable** object is created and passed in by the ArkUI framework when **onMeasureSize** is called, and is used in the measurement phase. Unlike **Layoutable** (used in the layout phase), Measurable is mainly used to measure the size of a child component. Developers set constraint conditions and obtain measurement results through the **measure** method. **Measurable** and **Layoutable** are two representations of the same child component in different layout phases. |
| [MeasureResult](arkts-arkui-common-comp-measureresult-i.md) | Provides the measurement result of the component. This API inherits from [SizeResult](arkts-arkui-common-comp-sizeresult-i.md). |
| [MenuElement](arkts-arkui-common-comp-menuelement-i.md) | Configures icon, text, and interaction information of a menu item. |
| [MenuGridStyleOptions](arkts-arkui-common-comp-menugridstyleoptions-i.md) | Defines the grid style of menu. |
| [MenuMaskType](arkts-arkui-common-comp-menumasktype-i.md) | Sets the mask type. |
| [MenuOptions](arkts-arkui-common-comp-menuoptions-i.md) | Configues menu item information, which is inherited from [ContextMenuOptions](arkts-arkui-common-comp-contextmenuoptions-i.md). |
| [MonitorDecoratorOptions](arkts-arkui-common-comp-monitordecoratoroptions-i.md) | Represents the configuration options of the **@Monitor** decorator. |
| [MotionBlurAnchor](arkts-arkui-common-comp-motionbluranchor-i.md) | Describes the coordinates of the motion blur anchor. |
| [MotionBlurOptions](arkts-arkui-common-comp-motionbluroptions-i.md) | Defines motion blur options. |
| [MotionPathOptions](arkts-arkui-common-comp-motionpathoptions-i.md) | Defines motion path configuration options of the component. |
| [MouseEvent](arkts-arkui-common-comp-mouseevent-i.md) | Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). |
| [MouseHistoricalPoint](arkts-arkui-common-comp-mousehistoricalpoint-i.md) | Mouse event historical point information. |
| [MultiShadowOptions](arkts-arkui-common-comp-multishadowoptions-i.md) | Defines shadow style properties. |
| [NestedScrollOptions](arkts-arkui-common-comp-nestedscrolloptions-i.md) | Implements an object used to configure the [nestedScroll](arkts-arkui-common-comp-scrollablecommonmethod-c.md#nestedscroll) attribute. |
| [OverlayOffset](arkts-arkui-common-comp-overlayoffset-i.md) | Offset of the overlay from the upper left corner. By default, the overlay is in the upper left corner of the component. |
| [OverlayOptions](arkts-arkui-common-comp-overlayoptions-i.md) |  |
| [PickerComponentTextStyle](arkts-arkui-common-comp-pickercomponenttextstyle-i.md) | Defines the text style shared by DatePickerComponent and UIPickerComponent. |
| [PickerDialogButtonStyle](arkts-arkui-common-comp-pickerdialogbuttonstyle-i.md) | Provide an interface for the button style of picker |
| [PickerTextStyle](arkts-arkui-common-comp-pickertextstyle-i.md) | Provide an interface for the text style of picker |
| [PixelRoundPolicy](arkts-arkui-common-comp-pixelroundpolicy-i.md) | Rounding strategy for the boundary of the current component. |
| [PixelStretchEffectOptions](arkts-arkui-common-comp-pixelstretcheffectoptions-i.md) | Describes the pixel stretch effect options. |
| [PopupBorderLinearGradient](arkts-arkui-common-comp-popupborderlineargradient-i.md) | Sets the color and direction of the linear gradient for the outlines. |
| [PopupCommonOptions](arkts-arkui-common-comp-popupcommonoptions-i.md) | Configures the parameters of a popup. You can use the [getPromptAction()](../../../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getpromptaction) method in [UIContext](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md) to obtain the [PromptAction](../arkts-apis/arkts-arkui-arkui-uicontext-uicontext-c.md) object, and then call the attributes of **options** when [openPopup](../../../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#openpopup18) or [updatePopup](../../../reference/apis-arkui/arkts-apis-uicontext-promptaction.md#updatepopup18) is called. |
| [PopupMaskType](arkts-arkui-common-comp-popupmasktype-i.md) | Sets the color of the mask. |
| [PopupMessageOptions](arkts-arkui-common-comp-popupmessageoptions-i.md) | Describes the popup message text style. |
| [PopupOptions](arkts-arkui-common-comp-popupoptions-i.md) | Provides the configuration options for the popup. |
| [PopupStateChangeParam](arkts-arkui-common-comp-popupstatechangeparam-i.md) | Display state of the popup. |
| [PreviewConfiguration](arkts-arkui-common-comp-previewconfiguration-i.md) | Configures the style of the preview image during custom drag operations. |
| [PreviewParams](arkts-arkui-common-comp-previewparams-i.md) | Implements a configuration object for @Preview parameters. Defines preview device attributes such as device type and screen state. |
| [ProvideOptions](arkts-arkui-common-comp-provideoptions-i.md) | Options of the **@Provide** decorator. You can use **allowOverride** to override the alias of an @Provide decorated variable with the same name in the same component tree. It is suitable for scenarios where a child component needs to override the alias of the **@Provide** decorated variable with the same name in the parent component, improving the flexibility of cross-level state management. For details, see [Support for the allowOverride Parameter](../../../ui/state-management/arkts-provide-and-consume.md). |
| [RadialGradientOptions](arkts-arkui-common-comp-radialgradientoptions-i.md) | Defines the radial gradient parameters. |
| [Rectangle](arkts-arkui-common-comp-rectangle-i.md) | The data type used to describe a rectangular area. |
| [RectResult](arkts-arkui-common-comp-rectresult-i.md) | Describes the position, width, and height of a component. |
| [ResponseRegion](arkts-arkui-common-comp-responseregion-i.md) | Defines a touch target consisting of an input tool type, touch position, and size. |
| [ReusableOptions](arkts-arkui-common-comp-reusableoptions-i.md) | Defines the parameters of a reusable custom component, which are used to configure the memory optimization strategy. They apply to scenarios where the memory usage of reusable custom components needs to be reduced. |
| [ReuseOptions](arkts-arkui-common-comp-reuseoptions-i.md) | Reuse options, used to configure the reuse ID. Components with the same reuse ID are reused with each other, improving the precision of reuse matching. |
| [RotateAngleOptions](arkts-arkui-common-comp-rotateangleoptions-i.md) | Rotation parameter option of the rotation angle on each axis. |
| [RotateOptions](arkts-arkui-common-comp-rotateoptions-i.md) | Defines component rotation parameters. |
| [ScaleOptions](arkts-arkui-common-comp-scaleoptions-i.md) | Defines the options of scale. |
| [SelectionOptions](arkts-arkui-common-comp-selectionoptions-i.md) | Provides the configuration options for text selection. |
| [ShadowOptions](arkts-arkui-common-comp-shadowoptions-i.md) | Provides the shadow attributes, including the blur radius, color, and offset along the x-axis and y-axis. |
| [sharedTransitionOptions](arkts-arkui-common-comp-sharedtransitionoptions-i.md) | Parameters of the shared element transition animation. |
| [SheetDismiss](arkts-arkui-common-comp-sheetdismiss-i.md) | Component sheet dismiss |
| [SheetOptions](arkts-arkui-common-comp-sheetoptions-i.md) | Optional attributes of the sheet. Inherits from [BindOptions](arkts-arkui-common-comp-bindoptions-i.md). |
| [SheetTitleOptions](arkts-arkui-common-comp-sheettitleoptions-i.md) | Component sheet title options |
| [SizeResult](arkts-arkui-common-comp-sizeresult-i.md) | Provides the component size information. |
| [SmartGestureShortcutOptions](arkts-arkui-common-comp-smartgestureshortcutoptions-i.md) | Smart gesture response behavior configuration object. |
| [SpringBackAction](arkts-arkui-common-comp-springbackaction-i.md) | Defines sheet spring back action |
| [StateStyles](arkts-arkui-common-comp-statestyles-i.md) | State-specific styles for the component. |
| [SweepGradientOptions](arkts-arkui-common-comp-sweepgradientoptions-i.md) | Defines the sweep gradient parameters. |
| [SystemAdaptiveOptions](arkts-arkui-common-comp-systemadaptiveoptions-i.md) | Provides parameters for system adaptive adjustments. By default, the system performs adaptive adjustments based on chip performance. |
| [TextContentControllerOptions](arkts-arkui-common-comp-textcontentcontrolleroptions-i.md) | Provides configuration options for text insertion operations in text input components. |
| [TextDecorationOptions](arkts-arkui-common-comp-textdecorationoptions-i.md) | Provides the text decoration options. |
| [TipsOptions](arkts-arkui-common-comp-tipsoptions-i.md) | Defines the parameters of the tooltip. |
| [TouchEvent](arkts-arkui-common-comp-touchevent-i.md) | Inherits from [BaseEvent](arkts-arkui-common-comp-baseevent-i.md). In non-event injection scenarios, **changedTouches** contains points resampled at the screen refresh rate, while **touches** contains points reported at the device's refresh rate. As such, **changedTouches** data may differ from **touches**. |
| [TouchObject](arkts-arkui-common-comp-touchobject-i.md) | Type of the touch event. |
| [TouchPadEventContact](arkts-arkui-common-comp-touchpadeventcontact-i.md) | Describes a contact in a raw touchpad event. |
| [TranslateOptions](arkts-arkui-common-comp-translateoptions-i.md) | Defines the options of translate. |
| [UICommonEvent](arkts-arkui-common-comp-uicommonevent-i.md) | Used to set the basic event callbacks of a component, covering events such as click, touch, show/hide, key, focus, floating, component area change, and visible area change. When the input parameter is undefined, the corresponding event callback is reset. This is suitable for scenarios where the basic event processing logic of a component is configured and cleared in a centralized manner. |
| [UIGestureEvent](arkts-arkui-common-comp-uigestureevent-i.md) | Used to set the gestures bound to a component. It supports dynamically adding normal gestures or parallel gestures to a component, and removing or clearing bound gestures by gesture tag. This is suitable for scenarios where component gesture interactions are adjusted at runtime. |
| [UIScrollableCommonEvent](arkts-arkui-common-comp-uiscrollablecommonevent-i.md) | Configures scroll event callbacks. |
| [VersionCondition](arkts-arkui-common-comp-versioncondition-i.md) | Defines VersionCondition interface |
| [VerticalAlignParam](arkts-arkui-common-comp-verticalalignparam-i.md) | Defines the alignment rule for child components in a relative layout component in the vertical direction. |
| [VisibleAreaEventOptions](arkts-arkui-common-comp-visibleareaeventoptions-i.md) | Parameters related to the visible area change. |
| [LayoutBorderInfo](arkts-arkui-common-comp-layoutborderinfo-i.md) | Provides the border information of the child component. |
| [LayoutChild](arkts-arkui-common-comp-layoutchild-i.md) | Provides the child component layout information. |
| [LayoutInfo](arkts-arkui-common-comp-layoutinfo-i.md) | Provides the child component layout information. |
| [TransitionOptions](arkts-arkui-common-comp-transitionoptions-i.md) | Defines the transition effect by setting parameters in the struct. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [BlurSnapshotOptions](arkts-arkui-common-comp-blursnapshotoptions-i-sys.md) | Defines the options for blur snapshot optimization. Setting this object enables blur optimization. |
| [DepthColorRGB](arkts-arkui-common-comp-depthcolorrgb-i-sys.md) | RGB color in depth space. |
| [DepthVector3](arkts-arkui-common-comp-depthvector3-i-sys.md) | 3D vector in depth space. |
| [DepthVector4](arkts-arkui-common-comp-depthvector4-i-sys.md) | 4D vector in depth space. |
| [EdgeLightParams](arkts-arkui-common-comp-edgelightparams-i-sys.md) | Defines the parameters of the edge light effect. |
| [GravityCenterOptions](arkts-arkui-common-comp-gravitycenteroptions-i-sys.md) | Defines the parameters of the center of gravity. |
| [LightSource](arkts-arkui-common-comp-lightsource-i-sys.md) | Each component allows for one light source. |
| [PixelMapMock](arkts-arkui-common-comp-pixelmapmock-i-sys.md) | pixelmap object with release function. |
| [PointLightStyle](arkts-arkui-common-comp-pointlightstyle-i-sys.md) | You apply a point light style by setting the light source that emits illumination and the components to be illuminated. |
| [SafeAreaInsetEdgeConfig](arkts-arkui-common-comp-safeareainsetedgeconfig-i-sys.md) | Defines custom content and layout settings for one safe area inset edge. |
| [SafeAreaInsetOptions](arkts-arkui-common-comp-safeareainsetoptions-i-sys.md) | Defines the complete inset configuration for all four edges of a component. |
| [SheetTitleBarBackgroundBlurOptions](arkts-arkui-common-comp-sheettitlebarbackgroundbluroptions-i-sys.md) | Custom options for title bar background blur. All sub-properties are optional; unset properties use system default values. |
| [SpatialEffectParams](arkts-arkui-common-comp-spatialeffectparams-i-sys.md) | Spatial effect params. |
| [SpatialPosition](arkts-arkui-common-comp-spatialposition-i-sys.md) | Spatial corner positions in 3D space. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [AccessibilityActionInterceptCallback](arkts-arkui-common-comp-accessibilityactioninterceptcallback-t.md) | Defines the callback type used in onAccessibilityActionIntercept. |
| [AccessibilityCallback](arkts-arkui-common-comp-accessibilitycallback-t.md) | Defines the callback type for accessibility hover events, active in accessibility mode. |
| [AccessibilityFocusCallback](arkts-arkui-common-comp-accessibilityfocuscallback-t.md) | Defines the callback type used in **onAccessibilityFocus**. |
| [AccessibilityTransparentCallback](arkts-arkui-common-comp-accessibilitytransparentcallback-t.md) | Provides the callback type for touch events that are not responded to by the accessibility hover event after a screen-reading accessibility application is enabled. |
| [AnimatableRectShape](arkts-arkui-common-comp-animatablerectshape-t.md) | Defines the AnimatableRectShape type. |
| [AnimationRange](arkts-arkui-common-comp-animationrange-t.md) | Sets the relative scale ratio at the start and end of the animation compared to the original preview image. |
| [AreaChangeCallback](arkts-arkui-common-comp-areachangecallback-t.md) | Callback type for the component area change event. |
| [BorderRadiusType](arkts-arkui-common-comp-borderradiustype-t.md) | Enumerates the border corner radius types. |
| [BuilderCallback](arkts-arkui-common-comp-buildercallback-t.md) | `BuilderCallback` is a type alias of the global `@Builder` function. It serves as the input parameter type of the `mutableBuilder` function and is used to specify the global `@Builder` function to be wrapped. |
| [BuilderMethodDecorator](arkts-arkui-common-comp-buildermethoddecorator-t.md) | Define Builder Decorator type with config. |
| [CircleShape](arkts-arkui-common-comp-circleshape-t.md) | Defines the CircleShape type. |
| [ComponentContent](arkts-arkui-common-comp-componentcontent-t.md) | Represents a constructor used to create a **ComponentContent** object. |
| [Context](arkts-arkui-common-comp-context-t.md) | Get context. |
| [CustomBuilder](arkts-arkui-common-comp-custombuilder-t.md) | Defines the CustomBuilder Type. |
| [CustomBuilderT](arkts-arkui-common-comp-custombuildert-t.md) | Defines the CustomBuilder type with parameter. |
| [DataLoadParams](arkts-arkui-common-comp-dataloadparams-t.md) | Defines the data loading parameters used during a drop operation. |
| [DataSyncOptions](arkts-arkui-common-comp-datasyncoptions-t.md) | Defines the input parameter object for **startDataLoading**. |
| [DragSpringLoadingConfiguration](arkts-arkui-common-comp-dragspringloadingconfiguration-t.md) | Defines the configuration parameters for drag hover detection. |
| [DrawContext](arkts-arkui-common-comp-drawcontext-t.md) | DrawContext |
| [EllipseShape](arkts-arkui-common-comp-ellipseshape-t.md) | Defines the EllipseShape type. |
| [EnvDecorator](arkts-arkui-common-comp-envdecorator-t.md) | Defines the **EnvDecorator** property decorator type. |
| [ExtendVersionDecorator](arkts-arkui-common-comp-extendversiondecorator-t.md) | Define Extend Decorator type with version control. |
| [Filter](arkts-arkui-common-comp-filter-t.md) | Represents a filter object. |
| [FractionStop](arkts-arkui-common-comp-fractionstop-t.md) | Defines a gradient blur stop. |
| [GestureCollectInterceptCallback](arkts-arkui-common-comp-gesturecollectinterceptcallback-t.md) | Defines the callback type used in [onGestureCollectIntercept](arkts-arkui-common-comp-commonmethod-c.md#ongesturecollectintercept). |
| [GestureRecognizerJudgeBeginCallback](arkts-arkui-common-comp-gesturerecognizerjudgebegincallback-t.md) | Represents a custom gesture recognizer judgment callback type. |
| [HandednessFollowMode](arkts-arkui-common-comp-handednessfollowmode-t.md) | Import the HandednessFollowMode type from a dialog. |
| [HoverCallback](arkts-arkui-common-comp-hovercallback-t.md) | Defines the callback type for hover events. |
| [ImageModifier](arkts-arkui-common-comp-imagemodifier-t.md) | ImageModifier |
| [InputEventListener](arkts-arkui-common-comp-inputeventlistener-t.md) | Input event listener callback type. |
| [IntentionCode](arkts-arkui-common-comp-intentioncode-t.md) | Intention corresponding to the key. |
| [Matrix4Transit](arkts-arkui-common-comp-matrix4transit-t.md) | Import the Matrix4Transit type object for common method. |
| [MonitorDecorator](arkts-arkui-common-comp-monitordecorator-t.md) | Represents the actual type of the **@Monitor** decorator. |
| [NavDestinationInfo](arkts-arkui-common-comp-navdestinationinfo-t.md) | The navigation destination information. |
| [NavigationInfo](arkts-arkui-common-comp-navigationinfo-t.md) | The navigation information. |
| [OnDidStopDraggingCallback](arkts-arkui-common-comp-ondidstopdraggingcallback-t.md) | Defines the callback invoked when the scrollable component stops being dragged. |
| [OnDragEventCallback](arkts-arkui-common-comp-ondrageventcallback-t.md) | Defines a callback for drag events. |
| [OnGetPreviewBadgeCallback](arkts-arkui-common-comp-ongetpreviewbadgecallback-t.md) | Called to obtain the number of selected items when the animation for gathering selected items upon long press is about to start. |
| [OnItemDragStartCallback](arkts-arkui-common-comp-onitemdragstartcallback-t.md) | Called when a list or grid element starts to be dragged. |
| [OnMoveHandler](arkts-arkui-common-comp-onmovehandler-t.md) | Defines the callback triggered when data is moved during drag-and-drop sorting. |
| [OnNeedSoftkeyboardCallback](arkts-arkui-common-comp-onneedsoftkeyboardcallback-t.md) | This callback is triggered when the component bound to this method determines whether a keyboard is required. Prerequisite: The component must be focusable; otherwise, this API does not take effect. |
| [OnScrollCallback](arkts-arkui-common-comp-onscrollcallback-t.md) | Triggered when the scrollable component scrolls. |
| [OnVisibleIndexesChangeCallback](arkts-arkui-common-comp-onvisibleindexeschangecallback-t.md) | Defines the callback type invoked when the indexes of the child components displayed by the lazy loading layout containers [LazyColumnLayout](../../../reference/apis-arkui/arkui-ts/ts-container-lazycolumnlayout.md), [LazyVGridLayout](arkts-arkui-lazyvgridlayout-comp.md), and [LazyVWaterFlowLayout](../../../reference/apis-arkui/arkui-ts/ts-container-lazyvwaterflowlayout.md) change. |
| [OnWillScrollCallback](arkts-arkui-common-comp-onwillscrollcallback-t.md) | Triggered when the scrollable component is about to scroll. |
| [OnWillStopDraggingCallback](arkts-arkui-common-comp-onwillstopdraggingcallback-t.md) | Defines the callback invoked when the scrollable component is released. |
| [Optional](arkts-arkui-common-comp-optional-t.md) | Defines the Optional type. The value can be **undefined**. |
| [PathShape](arkts-arkui-common-comp-pathshape-t.md) | Defines the PathShape type. |
| [PixelMap](arkts-arkui-common-comp-pixelmap-t.md) | Defines the PixelMap type object for ui component. |
| [PointerStyle](arkts-arkui-common-comp-pointerstyle-t.md) | Defines the mouse cursor style. |
| [PopupStateChangeCallback](arkts-arkui-common-comp-popupstatechangecallback-t.md) | Represents the callback invoked when the popup state changes. |
| [PromptActionDialogController](arkts-arkui-common-comp-promptactiondialogcontroller-t.md) | Import the DialogController type from promptAction. |
| [RectShape](arkts-arkui-common-comp-rectshape-t.md) | Defines the RectShape type. |
| [ReuseIdCallback](arkts-arkui-common-comp-reuseidcallback-t.md) | Triggered to obtain the reuse ID. |
| [ReusePoolOwnership](arkts-arkui-common-comp-reusepoolownership-t.md) | Defines the ownership type of the global reuse pool. |
| [RouterPageInfo](arkts-arkui-common-comp-routerpageinfo-t.md) | The router page information. |
| [ShouldBuiltInRecognizerParallelWithCallback](arkts-arkui-common-comp-shouldbuiltinrecognizerparallelwithcallback-t.md) | Represents the callback used to set the parallel relationship between built-in gestures and gestures of other components in the response chain. |
| [ShouldRecognizerParallelWithCallback](arkts-arkui-common-comp-shouldrecognizerparallelwithcallback-t.md) | Represents the callback used to set the parallel relationship between gestures of the current component and gestures of other components in the response chain. |
| [SizeChangeCallback](arkts-arkui-common-comp-sizechangecallback-t.md) | Callback type for component size changes. |
| [SpringLoadingContext](arkts-arkui-common-comp-springloadingcontext-t.md) | Defines callback context information, which is passed to the application in the hover detection callback to allow the application to access the drag status. |
| [StylesVersionDecorator](arkts-arkui-common-comp-stylesversiondecorator-t.md) | Define Styles Decorator type with version control. |
| [Summary](arkts-arkui-common-comp-summary-t.md) | Provides a summary of drag-related data. |
| [SymbolGlyphModifier](arkts-arkui-common-comp-symbolglyphmodifier-t.md) | Defines custom icon symbol configurations. |
| [SystemUiMaterial](arkts-arkui-common-comp-systemuimaterial-t.md) | Base class for system material objects. |
| [Theme](arkts-arkui-common-comp-theme-t.md) | Defines the **Theme** object. |
| [TipsMessageType](arkts-arkui-common-comp-tipsmessagetype-t.md) | Provides information about the tooltip. |
| [TouchTestDoneCallback](arkts-arkui-common-comp-touchtestdonecallback-t.md) | Defines the callback event type for dynamically specifying whether a gesture recognizer participates in gesture processing. The lifecycle of the parameters in the callback follows the callback itself, and the methods in the parameters can be used only synchronously within the callback. |
| [TransitionEffects](arkts-arkui-common-comp-transitioneffects-t.md) | Defines all transition effects. |
| [TransitionFinishCallback](arkts-arkui-common-comp-transitionfinishcallback-t.md) | Represents the type of callback for the end of a component's transition animation. |
| [UIContext](arkts-arkui-common-comp-uicontext-t.md) | UIContext |
| [UnifiedData](arkts-arkui-common-comp-unifieddata-t.md) | Defines drag-related data. |
| [UniformDataType](arkts-arkui-common-comp-uniformdatatype-t.md) | Defines the uniform data type. |
| [VisibleAreaChangeCallback](arkts-arkui-common-comp-visibleareachangecallback-t.md) | Represents a callback for visible area changes of the component. |
| [VisualEffect](arkts-arkui-common-comp-visualeffect-t.md) | Represents a visual effect configuration object. |
| [window](arkts-arkui-common-comp-window-t.md) | The type for window. |

<!--Del-->
### Types(System API)

| Name | Description |
| --- | --- |
| [Blender](arkts-arkui-common-comp-blender-t-sys.md) | Blender |
<!--DelEnd-->

### Enums

| Name | Description |
| --- | --- |
| [AccessibilityAction](arkts-arkui-common-comp-accessibilityaction-e.md) | Enumerates types of accessibility control operations triggered by components. |
| [AccessibilityActionInterceptResult](arkts-arkui-common-comp-accessibilityactioninterceptresult-e.md) | Enumerates possible results for accessibility action interception. |
| [AccessibilityRoleType](arkts-arkui-common-comp-accessibilityroletype-e.md) | Enumerates the component role types used by screen readers. |
| [AccessibilitySamePageMode](arkts-arkui-common-comp-accessibilitysamepagemode-e.md) | Enumerates the same-page modes for cross-process embedded components and their host applications. |
| [AdaptiveColor](arkts-arkui-common-comp-adaptivecolor-e.md) | Enumerates the adaptive color modes used for the background blur effect. |
| [AnchoredColorMode](arkts-arkui-common-comp-anchoredcolormode-e.md) |  |
| [AvailableLayoutArea](arkts-arkui-common-comp-availablelayoutarea-e.md) | Enumerates the reference sizes of the available layout area when the preview image width and height are set to percentages. |
| [BlendApplyType](arkts-arkui-common-comp-blendapplytype-e.md) | Defines how to apply the specified blend mode to the content of a view. |
| [BlendMode](arkts-arkui-common-comp-blendmode-e.md) | Blend mode. |
| [BlurStyle](arkts-arkui-common-comp-blurstyle-e.md) | Enumerates blur styles. |
| [BlurStyleActivePolicy](arkts-arkui-common-comp-blurstyleactivepolicy-e.md) | Enumerates the policies for activating the blur style. |
| [ChainStyle](arkts-arkui-common-comp-chainstyle-e.md) | Enumerates the chain styles in relative container. |
| [ContentClipMode](arkts-arkui-common-comp-contentclipmode-e.md) | Enumerates the content clipping modes for the scrollable container. |
| [DismissReason](arkts-arkui-common-comp-dismissreason-e.md) | Enumerates the reasons for popup dismissal. |
| [DragBehavior](arkts-arkui-common-comp-dragbehavior-e.md) | Describes the drag behavior. When [DragResult](arkts-arkui-common-comp-dragresult-e.md) is set to **DROP_ENABLED**, you can define **DragBehavior** as either **COPY** or **MOVE**. When **DragBehavior** is set to **COPY**, a plus sign will be displayed in the badge of the dragged object. When **DragBehavior** is set to **MOVE**, the plus sign will not be displayed. **DragBehavior** is used to indicate the intended way of handling data (either copy or move) without governing the actual data processing. This behavior is reported back to the drag source through **onDragEnd**, enabling the drag initiator to distinguish whether the operation results in a copy or a move of the data. |
| [DraggingSizeChangeEffect](arkts-arkui-common-comp-draggingsizechangeeffect-e.md) | Enumerates the transition effects for switching between the floating image (set through [bindContextMenu](arkts-arkui-common-comp-commonmethod-c.md#bindcontextmenu-2)) and the drag preview when both are configured on a component. |
| [DragPreviewMode](arkts-arkui-common-comp-dragpreviewmode-e.md) | Sets the display mode of the drag preview. |
| [DragResult](arkts-arkui-common-comp-dragresult-e.md) | Enumerates the results of drag operations and the drop-enabled states of components. |
| [EffectEdge](arkts-arkui-common-comp-effectedge-e.md) | Enumerates the edges where the edge effect is applied. |
| [EffectType](arkts-arkui-common-comp-effecttype-e.md) | Enum of using the effects template mode. |
| [FinishCallbackType](arkts-arkui-common-comp-finishcallbacktype-e.md) | Defines the type of the **onFinish** callback. |
| [HapticFeedbackMode](arkts-arkui-common-comp-hapticfeedbackmode-e.md) | Enumerates the haptic feedback modes used when the menu is displayed. |
| [HoverModeAreaType](arkts-arkui-common-comp-hovermodeareatype-e.md) | Enumerates the type of area in hover mode. |
| [KeyboardAvoidMode](arkts-arkui-common-comp-keyboardavoidmode-e.md) | Enumerates modes in which a popup responds when the keyboard is displayed. |
| [LayoutSafeAreaEdge](arkts-arkui-common-comp-layoutsafeareaedge-e.md) | Define the edges for expanding the safe area in layout. |
| [LayoutSafeAreaType](arkts-arkui-common-comp-layoutsafeareatype-e.md) | Enumerates the types for expanding layout safe areas. |
| [MenuGridPosition](arkts-arkui-common-comp-menugridposition-e.md) | The position of grid in menu. |
| [MenuKeyboardAvoidMode](arkts-arkui-common-comp-menukeyboardavoidmode-e.md) | Enumerates the modes in which the menu avoids the soft keyboard. |
| [MenuPolicy](arkts-arkui-common-comp-menupolicy-e.md) | Enumerates menu display policies. |
| [MenuPreviewMode](arkts-arkui-common-comp-menupreviewmode-e.md) | Defines the preview style of a menu. |
| [ModalMode](arkts-arkui-common-comp-modalmode-e.md) | Enumerates modal modes of the sub-window menu. |
| [ModalTransition](arkts-arkui-common-comp-modaltransition-e.md) | Defines modal transition type. |
| [OutlineStyle](arkts-arkui-common-comp-outlinestyle-e.md) | Enumerates outline styles. |
| [PreDragStatus](arkts-arkui-common-comp-predragstatus-e.md) | Defines the states before the drag gesture is triggered. |
| [PreviewScaleMode](arkts-arkui-common-comp-previewscalemode-e.md) | Enumerates the scale modes of the preview image. |
| [RepeatMode](arkts-arkui-common-comp-repeatmode-e.md) | Defines the Border Image Repeat Mode. |
| [ReusableMemOptStrategy](arkts-arkui-common-comp-reusablememoptstrategy-e.md) | Enumerates the memory optimization strategies of reusable custom components. |
| [SafeAreaEdge](arkts-arkui-common-comp-safeareaedge-e.md) | Edge of the safe area for expanding the layout. |
| [SafeAreaType](arkts-arkui-common-comp-safeareatype-e.md) | Enumerates the types for expanding layout safe areas. |
| [ScrollSizeMode](arkts-arkui-common-comp-scrollsizemode-e.md) | Define the scroll size mode of the sheet. |
| [ShadowStyle](arkts-arkui-common-comp-shadowstyle-e.md) | enum Shadow style |
| [ShadowType](arkts-arkui-common-comp-shadowtype-e.md) | Define the type of shadow |
| [SheetKeyboardAvoidMode](arkts-arkui-common-comp-sheetkeyboardavoidmode-e.md) | Define the mode of sheet how to avoid keyboard. |
| [SheetMode](arkts-arkui-common-comp-sheetmode-e.md) | Define the display mode of the sheet. |
| [SheetSize](arkts-arkui-common-comp-sheetsize-e.md) | Defines sheet size type. |
| [SheetTitleBarHoverMode](arkts-arkui-common-comp-sheettitlebarhovermode-e.md) | Enum of title bar hover modes. |
| [SheetType](arkts-arkui-common-comp-sheettype-e.md) | Defines the sheet type. |
| [SourceTool](arkts-arkui-common-comp-sourcetool-e.md) | Enumerates the tool types corresponding to the input sources. |
| [SourceType](arkts-arkui-common-comp-sourcetype-e.md) | Defines the device types corresponding to the input sources. |
| [SystemProperties](arkts-arkui-common-comp-systemproperties-e.md) | Defining Environment variable enumeration value. |
| [ThemeColorMode](arkts-arkui-common-comp-themecolormode-e.md) | Enumerates the color modes. |
| [TouchTestStrategy](arkts-arkui-common-comp-touchteststrategy-e.md) | Event dispatch strategy. |
| [TransitionEdge](arkts-arkui-common-comp-transitionedge-e.md) | Enumerates the transition edge types. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [DistortionMode](arkts-arkui-common-comp-distortionmode-e-sys.md) | Enum for distortion animation mode. |
| [DragAnimationType](arkts-arkui-common-comp-draganimationtype-e-sys.md) | Enumerates drag animation types. |
| [EdgeLightMode](arkts-arkui-common-comp-edgelightmode-e-sys.md) | Edge light animation mode enumeration. |
| [SafeAreaInsetAlignment](arkts-arkui-common-comp-safeareainsetalignment-e-sys.md) | Enumerates alignment positions for safe area inset content along its attachment edge. The alignment axis is horizontal for the top and bottom edges and vertical for the start and end edges. |
| [SheetTitleBarBackgroundBlur](arkts-arkui-common-comp-sheettitlebarbackgroundblur-e-sys.md) | Enum of title bar background blur styles. |
| [SpatialPositionMode](arkts-arkui-common-comp-spatialpositionmode-e-sys.md) | Spatial position mode. Indicates the coordinate system used by the corner positions. |
| [TransitionHierarchyStrategy](arkts-arkui-common-comp-transitionhierarchystrategy-e-sys.md) | Enumerates the strategies for the hierarchical position movement of **in** / **out** components in the component tree during the shared element transition process. |
<!--DelEnd-->
