# CancellationSignal (System API)

```TypeScript
class CancellationSignal
```

Cancellation signal used to proactively cancel an intent execution in progress. After creating an instance, the caller passes it through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal) to insightIntentDriver.execute, and can call cancel() afterwards to cancel that execution. cancel() is idempotent (only the first call takes effect), returns void, and does not throw. If the bound execution does not exist or has already ended, cancel() is a silent no-op; the final result is always converged through the Promise returned by execute() (after cancellation converges, the Promise is rejected with error code 16000139).

**Since:** 26.1.0

<!--Device-insightIntentDriver-class CancellationSignal--><!--Device-insightIntentDriver-class CancellationSignal-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## cancel

```TypeScript
cancel(): void
```

Cancels the in-flight intent execution bound to the current signal (if any). Calling this method immediately sets the local cancellation flag (isCancelled() returns true right away without waiting for an IPC round trip), then submits a cancellation request to the system, which runs the same cancellation chain as a timeout. This method returns after the cancellation request is submitted: it does not block waiting for the implementer to finish resource cleanup.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-cancel(): void--><!--Device-CancellationSignal-cancel(): void-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

## constructor

```TypeScript
constructor()
```

Creates a CancellationSignal instance.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-constructor()--><!--Device-CancellationSignal-constructor()-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

## isCancelled

```TypeScript
isCancelled(): boolean
```

Checks whether this signal has been cancelled.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-isCancelled(): boolean--><!--Device-CancellationSignal-isCancelled(): boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | True if cancel() has been called. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
