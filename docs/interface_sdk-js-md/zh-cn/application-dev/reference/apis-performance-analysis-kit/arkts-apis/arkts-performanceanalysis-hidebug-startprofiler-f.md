# startProfiler

## 导入模块

```TypeScript
import { hidebug } from '@kit.PerformanceAnalysisKit';
```

## startProfiler

```TypeScript
function startProfiler(type: ProfilerResourceType, callback: ProfilerCallback, config?: ProfilerConfig): Promise<void>
```

启动Profiler采集数据。启动后，当持续时间达到指定或默认的最大值，或结果文件超过限制时，系统会自动停止采集数据，并通过回调函数通知应用程序。

**起始版本：** 26.1.0

**模型约束：** 此接口可在Stage模型和FA模型下使用。

<!--Device-hidebug-function startProfiler(type: ProfilerResourceType, callback: ProfilerCallback, config?: ProfilerConfig): Promise<void>--><!--Device-hidebug-function startProfiler(type: ProfilerResourceType, callback: ProfilerCallback, config?: ProfilerConfig): Promise<void>-End-->

**系统能力：** SystemCapability.HiviewDFX.HiProfiler.HiDebug

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [ProfilerResourceType](arkts-performanceanalysis-hidebug-profilerresourcetype-e.md) | 是 | 目标资源类型。 |
| callback | [ProfilerCallback](arkts-performanceanalysis-hidebug-profilercallback-t.md) | 是 | 回调函数。 |
| config | [ProfilerConfig](arkts-performanceanalysis-hidebug-profilerconfig-i.md) | 否 | 资源采集的配置。<br>默认值：所有配置参数使用默认值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [11400416](../errorcode-hiviewdfx-hidebug-profiler.md#11400416-资源采集资源类型参数无效) | Invalid resource type. |
| [11400411](../errorcode-hiviewdfx-hidebug-profiler.md#11400411-资源采集最大持续时间参数无效) | Invalid maximum duration. |
| [11400412](../errorcode-hiviewdfx-hidebug-profiler.md#11400412-资源采集过滤大小参数无效) | Invalid filter size. |
| [11400413](../errorcode-hiviewdfx-hidebug-profiler.md#11400413-资源采集栈回溯深度参数无效) | Invalid stack depth. |
| [11400431](../errorcode-hiviewdfx-hidebug-profiler.md#11400431-资源采集异步嵌套深度参数无效) | Invalid nesting depth. |
| [11400432](../errorcode-hiviewdfx-hidebug-profiler.md#11400432-资源采集异步任务回栈深度参数无效) | Invalid async-stack depth. |
| [11400414](../errorcode-hiviewdfx-hidebug-profiler.md#11400414-资源采集统计间隔参数无效) | Invalid statistics interval. |
| [11400415](../errorcode-hiviewdfx-hidebug-profiler.md#11400415-资源采集采样大小参数无效) | Invalid sample interval bytes. |
| [11400421](../errorcode-hiviewdfx-hidebug-profiler.md#11400421-资源采集重复启动) | Resource profiler already started. |
| [11400423](../errorcode-hiviewdfx-hidebug-profiler.md#11400423-资源采集并行进程数超出限制) | The number of resource profiling processes exceeds. |
| [11400424](../errorcode-hiviewdfx-hidebug-profiler.md#11400424-资源采集与命令行工具或系统采集任务冲突) | Resource profiling conflicts with CLI tools or system profiling tasks. |
| [11400426](../errorcode-hiviewdfx-hidebug-profiler.md#11400426-资源采集每日配额超出限制) | The daily quota for resource collection has been exhausted. |
| [11400427](../errorcode-hiviewdfx-hidebug-profiler.md#11400427-系统cpu占用率过高) | The system CPU is overloaded. |
| [11400428](../errorcode-hiviewdfx-hidebug-profiler.md#11400428-系统可用内存不足) | The available memory space is insufficient. |
| [11400429](../errorcode-hiviewdfx-hidebug-profiler.md#11400429-系统可用存储空间不足) | The available storage space is insufficient. |
| [11400430](../errorcode-hiviewdfx-hidebug-profiler.md#11400430-资源采集启动或停止失败) | Other profiling errors. |
