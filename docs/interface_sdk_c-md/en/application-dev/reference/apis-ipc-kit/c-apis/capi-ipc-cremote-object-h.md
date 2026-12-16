# ipc_cremote_object.h

## Overview

This file provides C APIs for remote object creation, destruction, data sending, and remote object death status listening. These APIs are suitable for Inter-Process Communication (IPC) and Remote Procedure Call (RPC) communication scenarios.

**File to Include**: <IPCKit/ipc_cremote_object.h>

**Library**: libipc_capi.so

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCRemoteObject](capi-ipc-kit-ohipcremoteobject.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_IPC_MessageOption](capi-ohipcremoteobject-oh-ipc-messageoption.md) | OH_IPC_MessageOption | Defines IPC message options, which are used to configure request parameters during IPC communication. |
| [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) | OHIPCDeathRecipient | Defines the IPC death notification object, which is used to listen for the death event of a remote IPC object. After the **OHIPCDeathRecipient** object is created, it must be registered with the OHIPCRemoteObject object to take effect. If it is not registered, death events cannot be listened for. When a remote process terminates unexpectedly or is destroyed, the local process that has registered the death event listener will receive a death notification callback. This allows the local process to release related resources or handle errors in a timely manner. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_IPC_RequestMode](#oh_ipc_requestmode) | OH_IPC_RequestMode | Enumerates the IPC request modes. The synchronous request mode is suitable for scenarios where you need to wait for a response from the remote side. The asynchronous request mode is suitable for scenarios where you do not need to wait for a response or where you need to improve concurrent performance. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef int (\*OH_OnRemoteRequestCallback)(uint32_t code, const OHIPCParcel \*data, OHIPCParcel \*reply, void \*userData)](#oh_onremoterequestcallback) | OH_OnRemoteRequestCallback | Called to process the remote data request at the stub. <br>- This function is used to receive and process cross-process requests from the client when the server implements a custom IPC communication protocol. <br>- When the server capabilities need to be called across processes, the server uses this callback to process the specific service logic. <br>- This callback is triggered when the proxy sends a request through [OH_IPCRemoteProxy_SendRequest()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_sendrequest). <br>- The callback is executed in the Binder thread pool. Therefore, pay attention to thread security. The callback should return as soon as possible to avoid long-time blocking. Otherwise, the processing of other IPC requests may be affected. <br>- This function serves as the entry for message distribution and processing when the RPC server capability is implemented. |
| [typedef void (\*OH_OnRemoteDestroyCallback)(void \*userData)](#oh_onremotedestroycallback) | OH_OnRemoteDestroyCallback | Called when an observed object is destroyed. <br>- Release related resources (such as memory and file handles) when the stub object is destroyed. <br>- Notify other modules to synchronize the status when the object is destroyed. <br>- Clear private user data when the object is destroyed. |
| [OHIPCRemoteStub\* OH_IPCRemoteStub_Create(const char \*descriptor, OH_OnRemoteRequestCallback requestCallback, OH_OnRemoteDestroyCallback destroyCallback, void \*userData)](#oh_ipcremotestub_create) | - | Creates an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object, which is used on the stub side to create a server-side object for processing remote data requests from the proxy side. <br>- When a server needs to provide cross-process service capabilities, it can create a stub object as the server-side entity. <br>- It can also be used to implement the server side of custom IPC communication protocols, building RPC server capabilities. <br>- After the stub object is created, register it with the service manager using the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) APIs, so that it can be discovered and connected on the proxy side. <br>- Do not perform time-consuming operations in **requestCallback**, as they may block IPC communication. <br>- If time-consuming tasks need to be handled, return an error code in the callback and use a thread pool to process the tasks asynchronously. <br>- Ensure that the lifecycle of **userData** covers the lifecycle of the stub object to avoid dangling pointers. <br>- After the object is created by calling **OH_IPCRemoteStub_Create()**, it must be destroyed using [OH_IPCRemoteStub_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcremotestub_destroy) after use to release resources. <br>- If the object is not destroyed, memory leaks may occur. |
| [void OH_IPCRemoteStub_Destroy(OHIPCRemoteStub \*stub)](#oh_ipcremotestub_destroy) | - | Destroys the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object. <br>- Release the stub object when the server no longer needs to provide the IPC service. <br>- Clear IPC resources when the server exits or the module is uninstalled. <br>- This API must be used in pairs with [OH_IPCRemoteStub_Create()](capi-ipc-cremote-object-h.md#oh_ipcremotestub_create). <br>- This method must be called when the stub object is no longer used. <br>- If **destroyCallback** is passed during creation of an object, **destroyCallback** will be automatically triggered to release **userData** after the destruction. <br>- After the destruction, the stub object cannot be used for any operation. |
| [void OH_IPCRemoteProxy_Destroy(OHIPCRemoteProxy \*proxy)](#oh_ipcremoteproxy_destroy) | - | Destroys the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object. <br>- Release the proxy object when the client no longer needs to call the remote service. <br>- Clear IPC resources when the client exits or the module is uninstalled. <br>- You must call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove all added death event listeners before destroying the proxy object. <br>- If the proxy object is destroyed when the listener is not removed, the callback for the death event will be abnormal or memory leaks may occur. <br>- After the destruction, no method of the proxy can be called. |
| [int OH_IPCRemoteProxy_SendRequest(const OHIPCRemoteProxy \*proxy, uint32_t code, const OHIPCParcel \*data, OHIPCParcel \*reply, const OH_IPC_MessageOption \*option)](#oh_ipcremoteproxy_sendrequest) | - | Sends an IPC message from the proxy to the remote stub. This function supports both synchronous and asynchronous communication modes. <br>- When the client needs to call server capabilities across processes, it sends a request and receives a response. <br>- This function enables IPC between the client and the server. <br>- Call the service API of the remote service. <br>- The synchronous mode is suitable for requests that need to wait for a result, such as query operations. The asynchronous mode is suitable for requests that do not need to wait for a result, such as log reporting. <br>- Synchronous calls may block the current thread, which should not be used in UI threads to prevent lag. <br>- Although asynchronous calls do not block the thread, do not call the API in this mode too frequently to prevent overloading the IPC channel. <br>- You are advised to check whether the remote side is alive using [OH_IPCRemoteProxy_IsRemoteDead()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_isremotedead) before making a call. <br>- If the call fails, you are advised to retry or handle the error based on the returned error code. <br>- Frequent IPC calls may affect performance. You are advised to reduce the number of calls based on proper design of the communication protocol. |
| [int OH_IPCRemoteProxy_GetInterfaceDescriptor(OHIPCRemoteProxy \*proxy, char \*\*descriptor, int32_t \*len, OH_IPC_MemAllocator allocator)](#oh_ipcremoteproxy_getinterfacedescriptor) | - | Obtains the interface descriptor from the stub. <br>- The interface descriptor is the unique identifier of the stub object. It is used to identify the remote service type, check service version compatibility, or verify whether the remote service implements a specific interface. <br>- The memory of the returned descriptor string is allocated by the allocator provided by the user and needs to be released after use; otherwise, memory leaks will occur. <br>- Even if the function call fails, you should still check whether the descriptor is not null and release it accordingly. |
| [typedef void (\*OH_OnDeathRecipientCallback)(void \*userData)](#oh_ondeathrecipientcallback) | OH_OnDeathRecipientCallback | Called when the remote [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object dies unexpectedly. When <br>- the process accommodating the remote stub object exits abnormally or is killed by the system, the system triggers this callback to notify the client. <br>- The callback is executed in the Binder thread pool. Therefore, pay attention to thread security. Complex IPC operations are not recommended in the callback to avoid potential deadlock risks. <br>- This function is commonly used when the client needs to detect abnormal exits or crashes of the server, perform resource cleanup or state reset when the server object dies, or implement server liveness monitoring and fault recovery mechanisms. |
| [typedef void (\*OH_OnDeathRecipientDestroyCallback)(void \*userData)](#oh_ondeathrecipientdestroycallback) | OH_OnDeathRecipientDestroyCallback | Defines a callback to be invoked when the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object is destroyed. This function is usually used to release user private data or clear resources related to death listening when the death listening object is destroyed. |
| [OHIPCDeathRecipient\* OH_IPCDeathRecipient_Create(OH_OnDeathRecipientCallback deathRecipientCallback, OH_OnDeathRecipientDestroyCallback destroyCallback, void \*userData)](#oh_ipcdeathrecipient_create) | - | Creates an [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object, which allows a notification to be received when the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object dies unexpectedly. It is used to listen for the death status of a remote stub object. It is commonly used when the client needs to listen for death events of the server object, implement a mechanism for detecting abnormal server exits, or perform fault handling or automatic reconnection when the server crashes. <br>- The death callback is triggered when the remote stub object is destroyed or the process crashes. You are advised to release related resources, reset the state, and try to reconnect in the callback. <br>- The death callback may be executed on any thread, so thread safety must be taken into account. Avoid performing time-consuming operations in the callback. <br>- You are advised not to destroy the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object directly in the callback. Destroy the object outside the callback. <br>- Multiple proxies can share the same [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object, but you must ensure that it is removed from all proxies before destruction. <br>- If the proxy is already dead, adding a listener for death events will immediately trigger the callback. Therefore, you need to check the status before adding the listener. <br>- You are advised to create and add a death event listener during application initialization, and remove and destroy it when the application exits. <br>- After the listener is created, it must be added to the proxy object through [OH_IPCRemoteProxy_AddDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_adddeathrecipient). <br>- When the listener is no longer needed, you must first remove it using [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient). <br>- After removal, the object must be destroyed by calling [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy). |
| [void OH_IPCDeathRecipient_Destroy(OHIPCDeathRecipient \*recipient)](#oh_ipcdeathrecipient_destroy) | - | Destroys the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object. This function is commonly used to clear death event listening resources when the death events of remote objects no longer need to be listened for, or when the client exits or the module is uninstalled. <br>- This API must be used in pairs with [OH_IPCDeathRecipient_Create()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_create). <br>- You must call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove the listener object from all proxies before destroying it. <br>- Destroy the death event listening object when it is no longer needed. <br>- Destroying the object without removing the listener first may cause callback exceptions or memory leaks. <br>- If **destroyCallback** is passed during creation of an object, **destroyCallback** will be automatically triggered to release **userData** after the destruction. |
| [int OH_IPCRemoteProxy_AddDeathRecipient(OHIPCRemoteProxy \*proxy, OHIPCDeathRecipient \*recipient)](#oh_ipcremoteproxy_adddeathrecipient) | - | Subscribes to the death of an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object for an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object. This function is commonly used after the client starts, to register a server death event listener so that server exceptions can be detected in a timely manner, to implement server fault detection and automatic recovery mechanisms, and to release related resources or notify the user when the server becomes unavailable. <br>- Destroying the object without removing the listener first may cause callback exceptions or memory leaks. <br>- First call [OH_IPCDeathRecipient_Create()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_create) to create an object to be listened for. <br>- Call [OH_IPCRemoteProxy_AddDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_adddeathrecipient) to add a listener. <br>- During the listening, if the remote stub object dies, the listener will be triggered. <br>- Before destroying the proxy or recipient, call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove the listener. <br>- Call [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy) to destroy the listener. |
| [int OH_IPCRemoteProxy_RemoveDeathRecipient(OHIPCRemoteProxy \*proxy, OHIPCDeathRecipient \*recipient)](#oh_ipcremoteproxy_removedeathrecipient) | - | Unsubscribes from the death event of the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object. <br>- This function is commonly used to unsubscribe from the death event of the remote object when it is no longer needed or to unsubscribe from an old death event when switching to another service instance. <br>- If a listener object is no longer needed, call [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy) to destroy it. <br>- If the object is not destroyed, memory leaks may occur. |
| [int OH_IPCRemoteProxy_IsRemoteDead(const OHIPCRemoteProxy \*proxy)](#oh_ipcremoteproxy_isremotedead) | - | Checks whether the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object corresponding to the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object is dead. This function is commonly used to proactively check whether the server is alive before sending an IPC request, determine whether a reconnection is needed in the reconnection mechanism, and adopt different strategies based on the server's liveness status in the service logic. |

## Enum type description

### OH_IPC_RequestMode

```c
enum OH_IPC_RequestMode
```

**Description**

Enumerates the IPC request modes. The synchronous request mode is suitable for scenarios where you need to wait for a response from the remote side. The asynchronous request mode is suitable for scenarios where you do not need to wait for a response or where you need to improve concurrent performance.

<!--Device-enum OH_IPC_RequestMode--><!--Device-enum OH_IPC_RequestMode-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

| Enum item | Description |
| -- | -- |
| OH_IPC_REQUEST_MODE_SYNC = 0 | Synchronous request. Suitable for scenarios where you need to wait for a return result, such as query operations and simple request-response scenarios.<br><!--Device-OH_IPC_REQUEST_MODE_SYNC = 0--><!--Device-OH_IPC_REQUEST_MODE_SYNC = 0-End--> |
| OH_IPC_REQUEST_MODE_ASYNC = 1 | Asynchronous request. Suitable for scenarios where you do not need to obtain the result immediately or where operations are time-consuming, such as large-data transmission and background processing.<br><!--Device-OH_IPC_REQUEST_MODE_ASYNC = 1--><!--Device-OH_IPC_REQUEST_MODE_ASYNC = 1-End--> |


## Function description

### OH_OnRemoteRequestCallback()

```c
typedef int (*OH_OnRemoteRequestCallback)(uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, void *userData)
```

**Description**

Called to process the remote data request at the stub.<br>

- This function is used to receive and process cross-process requests from the client when the server implements a custom IPC communication protocol.<br>
- When the server capabilities need to be called across processes, the server uses this callback to process the specific service logic.<br>
- This callback is triggered when the proxy sends a request through [OH_IPCRemoteProxy_SendRequest()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_sendrequest).<br>
- The callback is executed in the Binder thread pool. Therefore, pay attention to thread security. The callback should return as soon as possible to avoid long-time blocking. Otherwise, the processing of other IPC requests may be affected.<br>
- This function serves as the entry for message distribution and processing when the RPC server capability is implemented.

<!--Device-typedef int (*OH_OnRemoteRequestCallback)(uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, void *userData)--><!--Device-typedef int (*OH_OnRemoteRequestCallback)(uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t code | Custom IPC command word, in the range of [0x01, 0x00ffffff]. It is advised to define code values in segments based on service modules to avoid conflicts between different functional commands. Examples: 0x01 to 0x100 can be used for basic functions, and 0x101 to 0x200 for extended functions. |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*data | Pointer to the request data object. It cannot be null or released in the function. |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*reply | Pointer to the response data object. It cannot be null or released in the function. If this function returns an error, data cannot be written to this parameter. |
| void \*userData | User private data. Pass this parameter when you need to access user-defined data in the callback function. If user data is not required, you can pass **NULL**. If this parameter is set to **NULL**, the callback function cannot access the user's private data. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns a custom error code in the range [1909000, 1909999] or a system error code otherwise.</li> <li>Returns [OH_IPC_INVALID_USER_ERROR_CODE](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the custom error code is out of the value range. </li> </ul> |

### OH_OnRemoteDestroyCallback()

```c
typedef void (*OH_OnRemoteDestroyCallback)(void *userData)
```

**Description**

Called when an observed object is destroyed.<br>

- Release related resources (such as memory and file handles) when the stub object is destroyed.<br>
- Notify other modules to synchronize the status when the object is destroyed.<br>
- Clear private user data when the object is destroyed.

<!--Device-typedef void (*OH_OnRemoteDestroyCallback)(void *userData)--><!--Device-typedef void (*OH_OnRemoteDestroyCallback)(void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*userData | User private data. Pass this parameter when you need to access user-defined data in the callback function. If user data is not required, pass **NULL**. If **NULL** is passed, the callback function cannot access the user's private data. |

### OH_IPCRemoteStub_Create()

```c
OHIPCRemoteStub* OH_IPCRemoteStub_Create(const char *descriptor, OH_OnRemoteRequestCallback requestCallback, OH_OnRemoteDestroyCallback destroyCallback, void *userData)
```

**Description**

Creates an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object, which is used on the stub side to create a server-side object for processing remote data requests from the proxy side.<br>

- When a server needs to provide cross-process service capabilities, it can create a stub object as the server-side entity.<br>
- It can also be used to implement the server side of custom IPC communication protocols, building RPC server capabilities.<br>
- After the stub object is created, register it with the service manager using the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) APIs, so that it can be discovered and connected on the proxy side.<br>
- Do not perform time-consuming operations in **requestCallback**, as they may block IPC communication.<br>
- If time-consuming tasks need to be handled, return an error code in the callback and use a thread pool to process the tasks asynchronously.<br>
- Ensure that the lifecycle of **userData** covers the lifecycle of the stub object to avoid dangling pointers.<br>
- After the object is created by calling **OH_IPCRemoteStub_Create()**, it must be destroyed using [OH_IPCRemoteStub_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcremotestub_destroy) after use to release resources.<br>
- If the object is not destroyed, memory leaks may occur.

<!--Device-OHIPCRemoteStub* OH_IPCRemoteStub_Create(const char *descriptor, OH_OnRemoteRequestCallback requestCallback, OH_OnRemoteDestroyCallback destroyCallback, void *userData)--><!--Device-OHIPCRemoteStub* OH_IPCRemoteStub_Create(const char *descriptor, OH_OnRemoteRequestCallback requestCallback, OH_OnRemoteDestroyCallback destroyCallback, void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*descriptor | Pointer to the descriptor of the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object to create. It cannot be **NULL**. The value is a string in the range of(0, 204800], in bytes. If the value is out of range, **NULL** is returned. You are advised to use a unique identifier string, for example, **com.example.myservice** or **MyService**. The format is typically a reverse domain name or a simple service name, which is used to identify different IPC service APIs. |
| [OH_OnRemoteRequestCallback](capi-ipc-cremote-object-h.md#oh_onremoterequestcallback) requestCallback | Callback used to process the data request. It cannot be **NULL**. |
| [OH_OnRemoteDestroyCallback](capi-ipc-cremote-object-h.md#oh_onremotedestroycallback) destroyCallback | Callback function for object destruction. Pass this parameter when you need to perform cleanup operations(such as releasing **userData** resources) when the stub object is destroyed. If cleanup is not required, leave this parameter empty or pass **NULL**. If no value is passed, no callback notification will be triggered upon object destruction. |
| void \*userData | User private data. Pass this parameter when you need to access user-defined data in the callback function. If user data is not required, pass **NULL**. When the parameter is set to **NULL**, the callback function cannot access user private data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCRemoteStub\*](capi-ohipcparcel-ohipcremotestub.md) | <ul> <li>Returns the pointer to the **OHIPCRemoteStub** object if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCRemoteStub_Destroy()

```c
void OH_IPCRemoteStub_Destroy(OHIPCRemoteStub *stub)
```

**Description**

Destroys the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object.<br>

- Release the stub object when the server no longer needs to provide the IPC service.<br>
- Clear IPC resources when the server exits or the module is uninstalled.<br>
- This API must be used in pairs with [OH_IPCRemoteStub_Create()](capi-ipc-cremote-object-h.md#oh_ipcremotestub_create).<br>
- This method must be called when the stub object is no longer used.<br>
- If **destroyCallback** is passed during creation of an object, **destroyCallback** will be automatically triggered to release **userData** after the destruction.<br>
- After the destruction, the stub object cannot be used for any operation.

<!--Device-void OH_IPCRemoteStub_Destroy(OHIPCRemoteStub *stub)--><!--Device-void OH_IPCRemoteStub_Destroy(OHIPCRemoteStub *stub)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) \*stub | Pointer to the **OHIPCRemoteStub** object to destroy. It cannot be null. |

### OH_IPCRemoteProxy_Destroy()

```c
void OH_IPCRemoteProxy_Destroy(OHIPCRemoteProxy *proxy)
```

**Description**

Destroys the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object.<br>

- Release the proxy object when the client no longer needs to call the remote service.<br>
- Clear IPC resources when the client exits or the module is uninstalled.<br>
- You must call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove all added death event listeners before destroying the proxy object.<br>
- If the proxy object is destroyed when the listener is not removed, the callback for the death event will be abnormal or memory leaks may occur.<br>
- After the destruction, no method of the proxy can be called.

<!--Device-void OH_IPCRemoteProxy_Destroy(OHIPCRemoteProxy *proxy)--><!--Device-void OH_IPCRemoteProxy_Destroy(OHIPCRemoteProxy *proxy)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object to destroy. It cannot be null. |

### OH_IPCRemoteProxy_SendRequest()

```c
int OH_IPCRemoteProxy_SendRequest(const OHIPCRemoteProxy *proxy, uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, const OH_IPC_MessageOption *option)
```

**Description**

Sends an IPC message from the proxy to the remote stub. This function supports both synchronous and asynchronous communication modes.<br>

- When the client needs to call server capabilities across processes, it sends a request and receives a response.<br>
- This function enables IPC between the client and the server.<br>
- Call the service API of the remote service.<br>
- The synchronous mode is suitable for requests that need to wait for a result, such as query operations. The asynchronous mode is suitable for requests that do not need to wait for a result, such as log reporting.<br>
- Synchronous calls may block the current thread, which should not be used in UI threads to prevent lag.<br>
- Although asynchronous calls do not block the thread, do not call the API in this mode too frequently to prevent overloading the IPC channel.<br>
- You are advised to check whether the remote side is alive using [OH_IPCRemoteProxy_IsRemoteDead()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_isremotedead) before making a call.<br>
- If the call fails, you are advised to retry or handle the error based on the returned error code.<br>
- Frequent IPC calls may affect performance. You are advised to reduce the number of calls based on proper design of the communication protocol.

<!--Device-int OH_IPCRemoteProxy_SendRequest(const OHIPCRemoteProxy *proxy, uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, const OH_IPC_MessageOption *option)--><!--Device-int OH_IPCRemoteProxy_SendRequest(const OHIPCRemoteProxy *proxy, uint32_t code, const OHIPCParcel *data, OHIPCParcel *reply, const OH_IPC_MessageOption *option)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object. It cannot be null. |
| uint32_t code | Custom IPC command word, in the range of [0x01, 0x00ffffff]. If the value is out of range, the **OH_IPC_CODE_OUT_OF_RANGE** error is returned. You are advised to define code values in segments based on service modules, and ensure that the same command word definitions are used on both the proxy side and the stub side. Different operations of the same service API should use distinct code values for identification. |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*data | Pointer to the request data object. It cannot be null. |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*reply | Pointer to the response data object. This parameter is used to store the response result. It cannot be null for a synchronous request, but can be null for an asynchronous request, in which case the response result is not stored. |
| [const OH_IPC_MessageOption](capi-ohipcremoteobject-oh-ipc-messageoption.md) \*option | Pointer to the message option, which is used to configure the IPC message sending mode( synchronous/asynchronous). Pass this parameter when the asynchronous mode or custom message option is required. For an asynchronous request, the request mode **OH_IPC_REQUEST_MODE_ASYNC** must be set. If no value is not passed or if this parameter is set to **NULL**, the synchronous mode **OH_IPC_REQUEST_MODE_SYNC** is used by default. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_DEAD_REMOTE_OBJECT](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the remote **OHIPCRemoteStub** object is dead.</li> <li>Returns [OH_IPC_CODE_OUT_OF_RANGE](capi-ipc-error-code-h.md#oh_ipc_errorcode) if **code** is out of range.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) or a custom error code within the range of [1909000, 1909999] in other cases. </li> </ul> |

### OH_IPCRemoteProxy_GetInterfaceDescriptor()

```c
int OH_IPCRemoteProxy_GetInterfaceDescriptor(OHIPCRemoteProxy *proxy, char **descriptor, int32_t *len, OH_IPC_MemAllocator allocator)
```

**Description**

Obtains the interface descriptor from the stub.<br>

- The interface descriptor is the unique identifier of the stub object. It is used to identify the remote service type, check service version compatibility, or verify whether the remote service implements a specific interface.<br>
- The memory of the returned descriptor string is allocated by the allocator provided by the user and needs to be released after use; otherwise, memory leaks will occur.<br>
- Even if the function call fails, you should still check whether the descriptor is not null and release it accordingly.

<!--Device-int OH_IPCRemoteProxy_GetInterfaceDescriptor(OHIPCRemoteProxy *proxy, char **descriptor, int32_t *len, OH_IPC_MemAllocator allocator)--><!--Device-int OH_IPCRemoteProxy_GetInterfaceDescriptor(OHIPCRemoteProxy *proxy, char **descriptor, int32_t *len, OH_IPC_MemAllocator allocator)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object. It cannot be null. |
| char \*\*descriptor | Pointer to the address of the memory for holding the interface descriptor. The memory is allocated by the allocator provided by the user and needs to be released. This pointer cannot be null. |
| int32_t \*len | Pointer to the length of the data to be written to the descriptor, including the terminator. This parameter cannot be null. |
| [OH_IPC_MemAllocator](capi-ipc-cparcel-h.md#oh_ipc_memallocator) allocator | Memory allocator specified by the user for allocating memory for **descriptor**. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_DEAD_REMOTE_OBJECT](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the remote **OHIPCRemoteStub** object is dead.</li> <li>Returns [OH_IPC_MEM_ALLOCATOR_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the memory allocation fails.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) or a user-defined error code if the data in the serialized object failed to be read. </li> </ul> |

### OH_OnDeathRecipientCallback()

```c
typedef void (*OH_OnDeathRecipientCallback)(void *userData)
```

**Description**

Called when the remote [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object dies unexpectedly. When<br>

- the process accommodating the remote stub object exits abnormally or is killed by the system, the system triggers this callback to notify the client.<br>
- The callback is executed in the Binder thread pool. Therefore, pay attention to thread security. Complex IPC operations are not recommended in the callback to avoid potential deadlock risks.<br>
- This function is commonly used when the client needs to detect abnormal exits or crashes of the server, perform resource cleanup or state reset when the server object dies, or implement server liveness monitoring and fault recovery mechanisms.

<!--Device-typedef void (*OH_OnDeathRecipientCallback)(void *userData)--><!--Device-typedef void (*OH_OnDeathRecipientCallback)(void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*userData | Pointer to user private data. Pass this parameter when user-defined data needs to be accessed in the death notification callback. If user data does not need to be accessed, this parameter can be left empty or set to **NULL**. If this parameter is set to **NULL**, the callback function cannot access the user's private data. |

### OH_OnDeathRecipientDestroyCallback()

```c
typedef void (*OH_OnDeathRecipientDestroyCallback)(void *userData)
```

**Description**

Defines a callback to be invoked when the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object is destroyed. This function is usually used to release user private data or clear resources related to death listening when the death listening object is destroyed.

<!--Device-typedef void (*OH_OnDeathRecipientDestroyCallback)(void *userData)--><!--Device-typedef void (*OH_OnDeathRecipientDestroyCallback)(void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| void \*userData | Pointer to user private data. Pass this parameter when user-defined data needs to be accessed in the death notification callback. If user data does not need to be accessed, this parameter can be omitted or set to NULL. If this parameter is set to NULL, the callback function cannot access the user's private data. |

### OH_IPCDeathRecipient_Create()

```c
OHIPCDeathRecipient* OH_IPCDeathRecipient_Create(OH_OnDeathRecipientCallback deathRecipientCallback, OH_OnDeathRecipientDestroyCallback destroyCallback, void *userData)
```

**Description**

Creates an [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object, which allows a notification to be received when the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object dies unexpectedly. It is used to listen for the death status of a remote stub object. It is commonly used when the client needs to listen for death events of the server object, implement a mechanism for detecting abnormal server exits, or perform fault handling or automatic reconnection when the server crashes.<br>

- The death callback is triggered when the remote stub object is destroyed or the process crashes. You are advised to release related resources, reset the state, and try to reconnect in the callback.<br>
- The death callback may be executed on any thread, so thread safety must be taken into account. Avoid performing time-consuming operations in the callback.<br>
- You are advised not to destroy the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object directly in the callback. Destroy the object outside the callback.<br>
- Multiple proxies can share the same [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object, but you must ensure that it is removed from all proxies before destruction.<br>
- If the proxy is already dead, adding a listener for death events will immediately trigger the callback. Therefore, you need to check the status before adding the listener.<br>
- You are advised to create and add a death event listener during application initialization, and remove and destroy it when the application exits.<br>
- After the listener is created, it must be added to the proxy object through [OH_IPCRemoteProxy_AddDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_adddeathrecipient).<br>
- When the listener is no longer needed, you must first remove it using [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient).<br>
- After removal, the object must be destroyed by calling [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy).

<!--Device-OHIPCDeathRecipient* OH_IPCDeathRecipient_Create(OH_OnDeathRecipientCallback deathRecipientCallback, OH_OnDeathRecipientDestroyCallback destroyCallback, void *userData)--><!--Device-OHIPCDeathRecipient* OH_IPCDeathRecipient_Create(OH_OnDeathRecipientCallback deathRecipientCallback, OH_OnDeathRecipientDestroyCallback destroyCallback, void *userData)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_OnDeathRecipientCallback](capi-ipc-cremote-object-h.md#oh_ondeathrecipientcallback) deathRecipientCallback | Callback to be invoked when the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is dead. It cannot be null. |
| [OH_OnDeathRecipientDestroyCallback](capi-ipc-cremote-object-h.md#oh_ondeathrecipientdestroycallback) destroyCallback | Callback to be invoked when the object is destroyed Pass this parameter when you need to perform cleanup operations(such as releasing user data resources) when the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object is destroyed. If cleanup is not required, you can leave this parameter empty or pass **NULL**. If this parameter is set to **NULL**, the object destruction event is not listened for. |
| void \*userData | Pointer to user private data. Pass this parameter when user-defined data needs to be accessed in the death notification callback. If user data does not need to be accessed, this parameter can be left empty or set to **NULL**. If this parameter is set to **NULL**, the callback function cannot access the user's private data. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCDeathRecipient\*](capi-ohipcremoteobject-ohipcdeathrecipient.md) | <ul> <li>Returns the pointer to the **OHIPCDeathRecipient** object if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCDeathRecipient_Destroy()

```c
void OH_IPCDeathRecipient_Destroy(OHIPCDeathRecipient *recipient)
```

**Description**

Destroys the [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) object. This function is commonly used to clear death event listening resources when the death events of remote objects no longer need to be listened for, or when the client exits or the module is uninstalled.<br>

- This API must be used in pairs with [OH_IPCDeathRecipient_Create()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_create).<br>
- You must call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove the listener object from all proxies before destroying it.<br>
- Destroy the death event listening object when it is no longer needed.<br>
- Destroying the object without removing the listener first may cause callback exceptions or memory leaks.<br>
- If **destroyCallback** is passed during creation of an object, **destroyCallback** will be automatically triggered to release **userData** after the destruction.

<!--Device-void OH_IPCDeathRecipient_Destroy(OHIPCDeathRecipient *recipient)--><!--Device-void OH_IPCDeathRecipient_Destroy(OHIPCDeathRecipient *recipient)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) \*recipient | Pointer to the **OHIPCDeathRecipient** object to destroy. It cannot be null. |

### OH_IPCRemoteProxy_AddDeathRecipient()

```c
int OH_IPCRemoteProxy_AddDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)
```

**Description**

Subscribes to the death of an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object for an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object. This function is commonly used after the client starts, to register a server death event listener so that server exceptions can be detected in a timely manner, to implement server fault detection and automatic recovery mechanisms, and to release related resources or notify the user when the server becomes unavailable.<br>

- Destroying the object without removing the listener first may cause callback exceptions or memory leaks.<br>
- First call [OH_IPCDeathRecipient_Create()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_create) to create an object to be listened for.<br>
- Call [OH_IPCRemoteProxy_AddDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_adddeathrecipient) to add a listener.<br>
- During the listening, if the remote stub object dies, the listener will be triggered.<br>
- Before destroying the proxy or recipient, call [OH_IPCRemoteProxy_RemoveDeathRecipient()](capi-ipc-cremote-object-h.md#oh_ipcremoteproxy_removedeathrecipient) to remove the listener.<br>
- Call [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy) to destroy the listener.

<!--Device-int OH_IPCRemoteProxy_AddDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)--><!--Device-int OH_IPCRemoteProxy_AddDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object that subscribes to the death notification. It cannot be null. |
| [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) \*recipient | Pointer to the object that receives the death notification of the remote proxy object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. </li> </ul> |

### OH_IPCRemoteProxy_RemoveDeathRecipient()

```c
int OH_IPCRemoteProxy_RemoveDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)
```

**Description**

Unsubscribes from the death event of the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object.<br>

- This function is commonly used to unsubscribe from the death event of the remote object when it is no longer needed or to unsubscribe from an old death event when switching to another service instance.<br>
- If a listener object is no longer needed, call [OH_IPCDeathRecipient_Destroy()](capi-ipc-cremote-object-h.md#oh_ipcdeathrecipient_destroy) to destroy it.<br>
- If the object is not destroyed, memory leaks may occur.

<!--Device-int OH_IPCRemoteProxy_RemoveDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)--><!--Device-int OH_IPCRemoteProxy_RemoveDeathRecipient(OHIPCRemoteProxy *proxy, OHIPCDeathRecipient *recipient)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object that unsubscribes from the death notification. It cannot be null. |
| [OHIPCDeathRecipient](capi-ohipcremoteobject-ohipcdeathrecipient.md) \*recipient | Pointer to the object that receives the death notification of the remote proxy object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if incorrect parameters are found.</li> <li>Returns [OH_IPC_INNER_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) in other cases. </li> </ul> |

### OH_IPCRemoteProxy_IsRemoteDead()

```c
int OH_IPCRemoteProxy_IsRemoteDead(const OHIPCRemoteProxy *proxy)
```

**Description**

Checks whether the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object corresponding to the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object is dead. This function is commonly used to proactively check whether the server is alive before sending an IPC request, determine whether a reconnection is needed in the reconnection mechanism, and adopt different strategies based on the server's liveness status in the service logic.

<!--Device-int OH_IPCRemoteProxy_IsRemoteDead(const OHIPCRemoteProxy *proxy)--><!--Device-int OH_IPCRemoteProxy_IsRemoteDead(const OHIPCRemoteProxy *proxy)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object to check. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns **1** if the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is dead; returns **0** otherwise. If a parameter is invalid(for example, **proxy** is **NULL**), the remote [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object does not exist or is considered dead and **1** is returned. </li> </ul> |


