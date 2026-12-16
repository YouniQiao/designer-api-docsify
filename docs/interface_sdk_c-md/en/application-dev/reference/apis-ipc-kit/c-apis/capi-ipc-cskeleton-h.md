# ipc_cskeleton.h

## Overview

Provides C APIs for managing the token IDs, credentials, process IDs(PIDs), user IDs(UIDs), and thread pool in the IPC framework. These APIs are mainly used for context and thread management in inter-process communication.

**File to Include**: <IPCKit/ipc_cskeleton.h>

**Library**: libipc_capi.so

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCSkeleton](capi-ipc-kit-ohipcskeleton.md)

## Summary

### Functions

| Name | Description |
| -- | -- |
| [void OH_IPCSkeleton_JoinWorkThread(void)](#oh_ipcskeleton_joinworkthread) | Joins this thread to the IPC worker thread pool so that it can process IPC requests. This function is applicable to scenarios where you need to customize the thread for processing IPC requests. For example, you can manually add worker threads when you need to expand the concurrent IPC processing capability, or you can use dedicated threads to process IPC requests in specific service scenarios to improve the response speed. <br>- This function is called only when IPC requests need to be processed. <br>- After this function is called, the current thread is registered as an IPC worker thread and participates in processing IPC requests from other processes. <br>- It is recommended that this function be used together with [OH_IPCSkeleton_StopWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_stopworkthread) to exit the thread pool correctly. |
| [void OH_IPCSkeleton_StopWorkThread(void)](#oh_ipcskeleton_stopworkthread) | Stops this thread and stops processing IPC requests. After this function is called, the current thread is removed from the IPC worker thread pool and will no longer be assigned tasks to process IPC requests. The thread can then perform other operations. <br>- This function should be called when IPC requests no longer need to be processed. <br>- Before calling this function, ensure that the current thread has been added to the thread pool by calling [OH_IPCSkeleton_JoinWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_joinworkthread). <br>- When a thread exits, ensure that all IPC transactions have been processed. |
| [uint64_t OH_IPCSkeleton_GetCallingTokenId(void)](#oh_ipcskeleton_getcallingtokenid) | Obtains the token ID of the caller. This function is applicable to scenarios where permission verification and identity identification are performed on the IPC server. Token IDs can be used to implement identity-based access control. This function must be called in the IPC context. Otherwise, the local token ID is returned. |
| [uint64_t OH_IPCSkeleton_GetFirstTokenId(void)](#oh_ipcskeleton_getfirsttokenid) | Obtains the token ID of the first caller in the IPC call chain. This function must be called in the IPC context. Otherwise, the local token ID is returned. This function is applicable to permission tracing and security audit scenarios in multi-level service calls. For example, it can be used to trace the identity of the original caller instead of the intermediate proxy service in permission audit, and to confirm the original permission source in cross-process permission inheritance verification. <br>- This function is meaningful only in multi-level IPC call scenarios. <br>- In single call scenarios, the return value is the same as that of [OH_IPCSkeleton_GetCallingTokenId()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_getcallingtokenid). |
| [uint64_t OH_IPCSkeleton_GetSelfTokenId(void)](#oh_ipcskeleton_getselftokenid) | Obtains the token ID of the current process. This function is applicable to scenarios where a process needs to authenticate itself and confirm its permission status. For example, a process can verify its permission status during service startup, check whether it has the permission to access specific resources during permission check, and identify its identity during security audit. This function can be called in any context and does not depend on the IPC context. |
| [uint64_t OH_IPCSkeleton_GetCallingPid(void)](#oh_ipcskeleton_getcallingpid) | Obtains the PID of the caller. This function is applicable to process-level permission control and security audit scenarios. For example, it can be used to check whether the caller process is in the trustlist during trustlist verification, record caller process information in audit logs for security tracing, and determine permissions based on the process ID during cross-process access control. This function must be called in the IPC context. Otherwise, the ID of the current process is returned. |
| [uint64_t OH_IPCSkeleton_GetCallingUid(void)](#oh_ipcskeleton_getcallinguid) | Obtains the UID of the caller. This function is applicable to user-level permission control and identity identification in multi-user environments. For example, it can be used to determine access permissions based on user IDs in permission management, isolate data access of different users in a multi-user system, and record user identities for behavior tracing in security audits. This function must be called in the IPC context. Otherwise, the ID of the current user is returned. |
| [int OH_IPCSkeleton_IsLocalCalling(void)](#oh_ipcskeleton_islocalcalling) | Checks whether the current IPC call is a local call. This function is often used to adopt different processing policies based on the calling type. This function must be called in the IPC context. |
| [int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)](#oh_ipcskeleton_setmaxworkthreadnum) | Sets the maximum number of threads in the IPC working thread pool to control the concurrent processing capability of IPC requests. <br>- It is recommended that this function be called during application startup to avoid frequent modifications during runtime. <br>- This configuration must be completed before[OH_IPCSkeleton_JoinWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_joinworkthread) is called to add threads to the working thread pool, ensuring that the thread pool works based on the configured size. <br>- After this function is called, the IPC framework manages the working threads based on the configured maximum number of threads. When the number of concurrent IPC requests exceeds the number of threads, the requests will be queued. <br>- This configuration affects the capacity control of threads subsequently added to the thread pool. Unless there are special requirements, you are advised not to change the maximum number of threads. <br>- Set this parameter based on the actual service scenario and device capability. If there are too many threads, system resource consumption increases. If there are too few threads, the IPC concurrent processing performance may be affected. |
| [int OH_IPCSkeleton_ResetCallingIdentity(char \*\*identity, int32_t \*len, OH_IPC_MemAllocator allocator)](#oh_ipcskeleton_resetcallingidentity) | Resets the caller identity credential(including the token ID, UID, and PID) to that of this process and returns the caller credential information. This function is applicable to scenarios where temporary permission escalation is required or operations need to be performed as a service process. For example, when a system service needs to access protected resources, the identity is temporarily switched to that of a service; in permission delegation scenarios, privileged operations are performed on behalf of a service. <br>- This function must be called in the IPC request processing context. <br>- After this function is called, the identity credential of the current IPC context is switched to that of the calling process, and the credential information of the original caller is returned for subsequent restoration. <br>- The returned credential information must be properly managed by the caller and released after use. <br>- This function must be used in pairs with [OH_IPCSkeleton_SetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_setcallingidentity) to restore the original credential after the operation is complete. <br>- Do not stay in the reset state for a long time, as this may affect permission verification. |
| [int OH_IPCSkeleton_SetCallingIdentity(const char \*identity)](#oh_ipcskeleton_setcallingidentity) | Sets the caller credential information to the IPC context. This function restores the identity credential of the IPC context to that of the original caller. This function must be called in the IPC request processing context. This function is applicable to scenarios where the normal permission needs to be restored after temporary permission elevation. For example, the caller identity is restored after the protected resource access is complete on the server, or the caller permission status is restored after the permission delegation operation is complete. <br>- After this function is called, the identity credentials of the IPC context are restored to the caller credentials previously saved by [OH_IPCSkeleton_ResetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_resetcallingidentity). <br>- This function should be called immediately after the operation that requires the server identity is complete. <br>- Identity credentials must be properly managed to prevent credential leaks. |
| [int OH_IPCSkeleton_IsHandlingTransaction(void)](#oh_ipcskeleton_ishandlingtransaction) | Checks whether an IPC request is being handled. This function is applicable to scenarios where condition judgment needs to be performed based on the current IPC processing status, such as avoiding reentrancy and checking the status. |

## Function description

### OH_IPCSkeleton_JoinWorkThread()

```c
void OH_IPCSkeleton_JoinWorkThread(void)
```

**Description**

Joins this thread to the IPC worker thread pool so that it can process IPC requests. This function is applicable to scenarios where you need to customize the thread for processing IPC requests. For example, you can manually add worker threads when you need to expand the concurrent IPC processing capability, or you can use dedicated threads to process IPC requests in specific service scenarios to improve the response speed.<br>

- This function is called only when IPC requests need to be processed.<br>
- After this function is called, the current thread is registered as an IPC worker thread and participates in processing IPC requests from other processes.<br>
- It is recommended that this function be used together with [OH_IPCSkeleton_StopWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_stopworkthread) to exit the thread pool correctly.

<!--Device-void OH_IPCSkeleton_JoinWorkThread(void)--><!--Device-void OH_IPCSkeleton_JoinWorkThread(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

### OH_IPCSkeleton_StopWorkThread()

```c
void OH_IPCSkeleton_StopWorkThread(void)
```

**Description**

Stops this thread and stops processing IPC requests. After this function is called, the current thread is removed from the IPC worker thread pool and will no longer be assigned tasks to process IPC requests. The thread can then perform other operations.<br>

- This function should be called when IPC requests no longer need to be processed.<br>
- Before calling this function, ensure that the current thread has been added to the thread pool by calling [OH_IPCSkeleton_JoinWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_joinworkthread).<br>
- When a thread exits, ensure that all IPC transactions have been processed.

<!--Device-void OH_IPCSkeleton_StopWorkThread(void)--><!--Device-void OH_IPCSkeleton_StopWorkThread(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

### OH_IPCSkeleton_GetCallingTokenId()

```c
uint64_t OH_IPCSkeleton_GetCallingTokenId(void)
```

**Description**

Obtains the token ID of the caller. This function is applicable to scenarios where permission verification and identity identification are performed on the IPC server. Token IDs can be used to implement identity-based access control. This function must be called in the IPC context. Otherwise, the local token ID is returned.

<!--Device-uint64_t OH_IPCSkeleton_GetCallingTokenId(void)--><!--Device-uint64_t OH_IPCSkeleton_GetCallingTokenId(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | <ul> <li>Token ID of the caller. </li> </ul> |

### OH_IPCSkeleton_GetFirstTokenId()

```c
uint64_t OH_IPCSkeleton_GetFirstTokenId(void)
```

**Description**

Obtains the token ID of the first caller in the IPC call chain. This function must be called in the IPC context. Otherwise, the local token ID is returned. This function is applicable to permission tracing and security audit scenarios in multi-level service calls. For example, it can be used to trace the identity of the original caller instead of the intermediate proxy service in permission audit, and to confirm the original permission source in cross-process permission inheritance verification.<br>

- This function is meaningful only in multi-level IPC call scenarios.<br>
- In single call scenarios, the return value is the same as that of [OH_IPCSkeleton_GetCallingTokenId()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_getcallingtokenid).

<!--Device-uint64_t OH_IPCSkeleton_GetFirstTokenId(void)--><!--Device-uint64_t OH_IPCSkeleton_GetFirstTokenId(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | <ul> <li>Token ID of the first client that initiates the IPC call. </li> </ul> |

### OH_IPCSkeleton_GetSelfTokenId()

```c
uint64_t OH_IPCSkeleton_GetSelfTokenId(void)
```

**Description**

Obtains the token ID of the current process. This function is applicable to scenarios where a process needs to authenticate itself and confirm its permission status. For example, a process can verify its permission status during service startup, check whether it has the permission to access specific resources during permission check, and identify its identity during security audit. This function can be called in any context and does not depend on the IPC context.

<!--Device-uint64_t OH_IPCSkeleton_GetSelfTokenId(void)--><!--Device-uint64_t OH_IPCSkeleton_GetSelfTokenId(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | <ul> <li>Token ID of the current process. </li> </ul> |

### OH_IPCSkeleton_GetCallingPid()

```c
uint64_t OH_IPCSkeleton_GetCallingPid(void)
```

**Description**

Obtains the PID of the caller. This function is applicable to process-level permission control and security audit scenarios. For example, it can be used to check whether the caller process is in the trustlist during trustlist verification, record caller process information in audit logs for security tracing, and determine permissions based on the process ID during cross-process access control. This function must be called in the IPC context. Otherwise, the ID of the current process is returned.

<!--Device-uint64_t OH_IPCSkeleton_GetCallingPid(void)--><!--Device-uint64_t OH_IPCSkeleton_GetCallingPid(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | <ul> <li>PID of the caller. </li> </ul> |

### OH_IPCSkeleton_GetCallingUid()

```c
uint64_t OH_IPCSkeleton_GetCallingUid(void)
```

**Description**

Obtains the UID of the caller. This function is applicable to user-level permission control and identity identification in multi-user environments. For example, it can be used to determine access permissions based on user IDs in permission management, isolate data access of different users in a multi-user system, and record user identities for behavior tracing in security audits. This function must be called in the IPC context. Otherwise, the ID of the current user is returned.

<!--Device-uint64_t OH_IPCSkeleton_GetCallingUid(void)--><!--Device-uint64_t OH_IPCSkeleton_GetCallingUid(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| uint64_t | <ul> <li>UID of the caller. </li> </ul> |

### OH_IPCSkeleton_IsLocalCalling()

```c
int OH_IPCSkeleton_IsLocalCalling(void)
```

**Description**

Checks whether the current IPC call is a local call. This function is often used to adopt different processing policies based on the calling type. This function must be called in the IPC context.

<!--Device-int OH_IPCSkeleton_IsLocalCalling(void)--><!--Device-int OH_IPCSkeleton_IsLocalCalling(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns **1** if a local calling is in progress; returns **0** otherwise. </li> </ul> |

### OH_IPCSkeleton_SetMaxWorkThreadNum()

```c
int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)
```

**Description**

Sets the maximum number of threads in the IPC working thread pool to control the concurrent processing capability of IPC requests.<br>

- It is recommended that this function be called during application startup to avoid frequent modifications during runtime.<br>
- This configuration must be completed before[OH_IPCSkeleton_JoinWorkThread()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_joinworkthread) is called to add threads to the working thread pool, ensuring that the thread pool works based on the configured size.<br>
- After this function is called, the IPC framework manages the working threads based on the configured maximum number of threads. When the number of concurrent IPC requests exceeds the number of threads, the requests will be queued.<br>
- This configuration affects the capacity control of threads subsequently added to the thread pool. Unless there are special requirements, you are advised not to change the maximum number of threads.<br>
- Set this parameter based on the actual service scenario and device capability. If there are too many threads, system resource consumption increases. If there are too few threads, the IPC concurrent processing performance may be affected.

<!--Device-int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)--><!--Device-int OH_IPCSkeleton_SetMaxWorkThreadNum(const int maxThreadNum)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const int maxThreadNum | Maximum number of worker threads to set. The value range is [1, 32]. The default value is **16**. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. </li> </ul> |

### OH_IPCSkeleton_ResetCallingIdentity()

```c
int OH_IPCSkeleton_ResetCallingIdentity(char **identity, int32_t *len, OH_IPC_MemAllocator allocator)
```

**Description**

Resets the caller identity credential(including the token ID, UID, and PID) to that of this process and returns the caller credential information. This function is applicable to scenarios where temporary permission escalation is required or operations need to be performed as a service process. For example, when a system service needs to access protected resources, the identity is temporarily switched to that of a service; in permission delegation scenarios, privileged operations are performed on behalf of a service.<br>

- This function must be called in the IPC request processing context.<br>
- After this function is called, the identity credential of the current IPC context is switched to that of the calling process, and the credential information of the original caller is returned for subsequent restoration.<br>
- The returned credential information must be properly managed by the caller and released after use.<br>
- This function must be used in pairs with [OH_IPCSkeleton_SetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_setcallingidentity) to restore the original credential after the operation is complete.<br>
- Do not stay in the reset state for a long time, as this may affect permission verification.

<!--Device-int OH_IPCSkeleton_ResetCallingIdentity(char **identity, int32_t *len, OH_IPC_MemAllocator allocator)--><!--Device-int OH_IPCSkeleton_ResetCallingIdentity(char **identity, int32_t *len, OH_IPC_MemAllocator allocator)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| char \*\*identity | Double pointer to the address of the memory for holding the caller identity information such as the token ID, UID, and PID of the caller. The memory is allocated by the allocator provided by the user and needs to be released after use. This parameter cannot be null. |
| int32_t \*len | Pointer to the length of the data written to the identity, in bytes. This parameter is used to notify the caller of the actual size of the credential data so that the memory can be correctly used and deallocated later. This parameter cannot be null. |
| [OH_IPC_MemAllocator](capi-ipc-cparcel-h.md#oh_ipc_memallocator) allocator | Memory allocator specified by the user for allocating memory for **identity**. You can use a custom allocator to control the memory allocation policy(for example, using shared memory or heap memory). This parameter cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_MEM_ALLOCATOR_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the memory allocation fails.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. </li> </ul> |

### OH_IPCSkeleton_SetCallingIdentity()

```c
int OH_IPCSkeleton_SetCallingIdentity(const char *identity)
```

**Description**

Sets the caller credential information to the IPC context. This function restores the identity credential of the IPC context to that of the original caller. This function must be called in the IPC request processing context. This function is applicable to scenarios where the normal permission needs to be restored after temporary permission elevation. For example, the caller identity is restored after the protected resource access is complete on the server, or the caller permission status is restored after the permission delegation operation is complete.<br>

- After this function is called, the identity credentials of the IPC context are restored to the caller credentials previously saved by [OH_IPCSkeleton_ResetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_resetcallingidentity).<br>
- This function should be called immediately after the operation that requires the server identity is complete.<br>
- Identity credentials must be properly managed to prevent credential leaks.

<!--Device-int OH_IPCSkeleton_SetCallingIdentity(const char *identity)--><!--Device-int OH_IPCSkeleton_SetCallingIdentity(const char *identity)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*identity | Pointer to the caller identity, which cannot be NULL. The value is returned by [OH_IPCSkeleton_ResetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_resetcallingidentity). This API must be used in pairs with [OH_IPCSkeleton_ResetCallingIdentity()](capi-ipc-cskeleton-h.md#oh_ipcskeleton_resetcallingidentity). |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. </li> </ul> |

### OH_IPCSkeleton_IsHandlingTransaction()

```c
int OH_IPCSkeleton_IsHandlingTransaction(void)
```

**Description**

Checks whether an IPC request is being handled. This function is applicable to scenarios where condition judgment needs to be performed based on the current IPC processing status, such as avoiding reentrancy and checking the status.

<!--Device-int OH_IPCSkeleton_IsHandlingTransaction(void)--><!--Device-int OH_IPCSkeleton_IsHandlingTransaction(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns **1** if the IPC request is being processed; returns **0** otherwise. </li> </ul> |


