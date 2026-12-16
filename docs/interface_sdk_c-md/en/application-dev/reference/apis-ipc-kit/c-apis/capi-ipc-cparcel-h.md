# ipc_cparcel.h

## Overview

Provides C APIs for data serialization and deserialization for IPC, which are used to encode and decode data during communication.

**File to Include**: <IPCKit/ipc_cparcel.h>

**Library**: libipc_capi.so

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Related module**: [OHIPCParcel](capi-ipc-kit-ohipcparcel.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) | OHIPCParcel | IPC serialization object, used for serializing and deserializing data in cross-process communication. This object must be created and destroyed through related functions. You must follow the lifecycle management specifications of the object and properly manage memory resources. |
| [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) | OHIPCRemoteProxy | IPC remote proxy object, which is used on the client side to proxy the capabilities of a remote service to implement cross-process communication. This object encapsulates a reference to the remote service and supports sending requests to and receiving responses from the remote service. It is applicable to scenarios that require cross-process service capability invocation, such as cross-process service calls, system service access, and cross-application data sharing. Using this object simplifies the implementation of cross-process communication and improves development efficiency. |
| [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) | OHIPCRemoteStub | Defines an IPC remote service object. This struct is used to represent a remote service on the server. As an entity on the server in IPC, it processes requests from the client and implements cross-process communication. **OHIPCRemoteStub** is a core struct provided by IPC Kit. It simplifies the IPC service development process and provides a unified request processing mechanism, helping you quickly implement cross-process communication capabilities. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void\* (\*OH_IPC_MemAllocator)(int32_t len)](#oh_ipc_memallocator) | OH_IPC_MemAllocator | Defines the type of a memory allocation function, which is used to customize the memory allocation policy for IPC. This method is commonly used in scenarios that require special memory management, such as shared memory transmission, memory pool management, and limiting memory usage. |
| [OHIPCParcel\* OH_IPCParcel_Create(void)](#oh_ipcparcel_create) | - | Creates an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for data serialization in IPC. <br>- An [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object is allocated and initialized in memory. <br>- The object is initially empty, and its serializable size must not exceed 204,800 bytes. <br>- Concurrent access to the same object from multiple threads is not supported. <br>- Typical usage flow: **OH_IPCParcel_Create()** → Data read/write operations → [OH_IPCParcel_Destroy()](capi-ipc-cparcel-h.md#oh_ipcparcel_destroy) |
| [void OH_IPCParcel_Destroy(OHIPCParcel \*parcel)](#oh_ipcparcel_destroy) | - | Destroys an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- The memory buffer occupied by the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object is released. <br>- All data in the object is cleared and the memory occupied by the object is released. <br>- Before calling this function, ensure that no other thread is using the object to be destroyed. <br>- After calling this function, you are advised to set the pointer to **NULL** to avoid dangling pointers. <br>- This function must be used in pairs with [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create). <br>- Ensure that all required data has been read for the object before destroying the object. <br>- Only objects created by calling [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create) can be destroyed. After an object is destroyed, it cannot be accessed anymore. Do not call this function multiple times for the same object. |
| [int OH_IPCParcel_GetDataSize(const OHIPCParcel \*parcel)](#oh_ipcparcel_getdatasize) | - | Obtains the data size of an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as monitoring data transmission progress, checking whether the size limit of serialized data for IPC has been exceeded, and debugging data read/write processes. <br>- This function calculates the total number of bytes of data that has been written to the **Parcel** object. <br>- After this function is called, the read/write position or the data content of the **Parcel** object is not changed. |
| [int OH_IPCParcel_GetWritableBytes(const OHIPCParcel \*parcel)](#oh_ipcparcel_getwritablebytes) | - | Obtains the number of bytes that can be written to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as checking whether there is enough space to write more data, preventing write overflow, and performing pre-checks before batch writes. <br>- This function calculates the size of the remaining writable space in the **Parcel** object. <br>- After this function is called, the read/write position or the data content of the **Parcel** object is not changed. |
| [int OH_IPCParcel_GetReadableBytes(const OHIPCParcel \*parcel)](#oh_ipcparcel_getreadablebytes) | - | Obtains the number of remaining bytes that can be read from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as checking how much data is available to read, reading data cyclically, and debugging the data reading process. <br>- This function calculates the number of bytes of unread data in the **Parcel** object. <br>- After this function is called, the read/write position or the data content of the **Parcel** object is not changed. |
| [int OH_IPCParcel_GetReadPosition(const OHIPCParcel \*parcel)](#oh_ipcparcel_getreadposition) | - | Obtains the position where data is read in an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as recording the read position for later restoration, working with [OH_IPCParcel_RewindReadPosition()](capi-ipc-cparcel-h.md#oh_ipcparcel_rewindreadposition) to enable repeated reads, and debugging the data reading progress. <br>- This function returns the current read position of the **Parcel** object. <br>- After this function is called, the read/write position or the data content of the **Parcel** object is not changed. |
| [int OH_IPCParcel_GetWritePosition(const OHIPCParcel \*parcel)](#oh_ipcparcel_getwriteposition) | - | Obtains the position where data is written in an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as recording the write position, working with [OH_IPCParcel_RewindWritePosition()](capi-ipc-cparcel-h.md#oh_ipcparcel_rewindwriteposition) to correct write errors, and debugging the data write progress. <br>- This function returns the current write position of the **Parcel** object. <br>- After this function is called, the read/write position or the data content of the **Parcel** object is not changed. |
| [int OH_IPCParcel_RewindReadPosition(OHIPCParcel \*parcel, uint32_t newReadPos)](#oh_ipcparcel_rewindreadposition) | - | Resets the read position of the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object to the specified position. This function is commonly used in scenarios where data needs to be parsed repeatedly. <br>- The read pointer is moved to the position specified by **newReadPos**. This position must be within the range of [0, current data size]. <br>- The read data remains unchanged. <br>- Subsequent read operations start from the new position. |
| [int OH_IPCParcel_RewindWritePosition(OHIPCParcel \*parcel, uint32_t newWritePos)](#oh_ipcparcel_rewindwriteposition) | - | Resets the write position of the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object to the specified position. This function is usually used in scenarios where data errors need to be corrected after data is written, data needs to be rewritten by segment, or some write operations need to be canceled. <br>- The write pointer is moved to the position specified by **newWritePos**. This position must be within the range of [0, current data size]. <br>- Resetting the position may cause some data to be overwritten or invalidated. Use this function with caution. <br>- Subsequent write operations start from the new position. <br>- Resetting the write position does not affect the read position. |
| [int OH_IPCParcel_WriteInt8(OHIPCParcel \*parcel, int8_t value)](#oh_ipcparcel_writeint8) | - | Writes an int8_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint8). <br>- Calling sequence: First call **OH_IPCParcel_WriteInt8()** to write data, and then call [OH_IPCParcel_ReadInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint8) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadInt8(const OHIPCParcel \*parcel, int8_t \*value)](#oh_ipcparcel_readint8) | - | Reads an int8_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint8). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteInt16(OHIPCParcel \*parcel, int16_t value)](#oh_ipcparcel_writeint16) | - | Writes an int16_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint16). <br>- Calling sequence: First call **OH_IPCParcel_WriteInt16()** to write data, and then call [OH_IPCParcel_ReadInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint16) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadInt16(const OHIPCParcel \*parcel, int16_t \*value)](#oh_ipcparcel_readint16) | - | Reads an int16_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint16). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteInt32(OHIPCParcel \*parcel, int32_t value)](#oh_ipcparcel_writeint32) | - | Writes an int32_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint32). <br>- Calling sequence: First call **OH_IPCParcel_WriteInt32()** to write data, and then call [OH_IPCParcel_ReadInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint32) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadInt32(const OHIPCParcel \*parcel, int32_t \*value)](#oh_ipcparcel_readint32) | - | Reads an int32_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint32). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteInt64(OHIPCParcel \*parcel, int64_t value)](#oh_ipcparcel_writeint64) | - | Writes an int64_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint64). <br>- Calling sequence: First call **OH_IPCParcel_WriteInt64()** to write data, and then call [OH_IPCParcel_ReadInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint64) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadInt64(const OHIPCParcel \*parcel, int64_t \*value)](#oh_ipcparcel_readint64) | - | Reads an int64_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint64). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteUint8(OHIPCParcel \*parcel, uint8_t value)](#oh_ipcparcel_writeuint8) | - | Writes a uint8_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint8). <br>- Calling sequence: First call **OH_IPCParcel_WriteUint8()** to write data, and then call [OH_IPCParcel_ReadUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint8) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadUint8(const OHIPCParcel \*parcel, uint8_t \*value)](#oh_ipcparcel_readuint8) | - | Reads a uint8_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint8). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteUint16(OHIPCParcel \*parcel, uint16_t value)](#oh_ipcparcel_writeuint16) | - | Writes a uint16_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint16). <br>- Calling sequence: First call **OH_IPCParcel_WriteUint16()** to write data, and then call [OH_IPCParcel_ReadUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint16) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadUint16(const OHIPCParcel \*parcel, uint16_t \*value)](#oh_ipcparcel_readuint16) | - | Reads a uint16_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint16). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteUint32(OHIPCParcel \*parcel, uint32_t value)](#oh_ipcparcel_writeuint32) | - | Writes a uint32_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint32). <br>- Calling sequence: First call **OH_IPCParcel_WriteUint32()** to write data, and then call [OH_IPCParcel_ReadUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint32) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadUint32(const OHIPCParcel \*parcel, uint32_t \*value)](#oh_ipcparcel_readuint32) | - | Reads a uint32_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint32). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteUint64(OHIPCParcel \*parcel, uint64_t value)](#oh_ipcparcel_writeuint64) | - | Writes a uint64_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint64). <br>- Calling sequence: First call **OH_IPCParcel_WriteUint64()** to write data, and then call [OH_IPCParcel_ReadUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint64) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadUint64(const OHIPCParcel \*parcel, uint64_t \*value)](#oh_ipcparcel_readuint64) | - | Reads a uint64_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint64). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteFloat(OHIPCParcel \*parcel, float value)](#oh_ipcparcel_writefloat) | - | Writes a float value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfloat). <br>- Calling sequence: First call **OH_IPCParcel_WriteFloat()** to write data, and then call [OH_IPCParcel_ReadFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfloat) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadFloat(const OHIPCParcel \*parcel, float \*value)](#oh_ipcparcel_readfloat) | - | Reads a float value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_writefloat). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteDouble(OHIPCParcel \*parcel, double value)](#oh_ipcparcel_writedouble) | - | Writes a double value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_readdouble). <br>- Calling sequence: First call **OH_IPCParcel_WriteDouble()** to write data, and then call [OH_IPCParcel_ReadDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_readdouble) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). |
| [int OH_IPCParcel_ReadDouble(const OHIPCParcel \*parcel, double \*value)](#oh_ipcparcel_readdouble) | - | Reads a double value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_WriteDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_writedouble). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. |
| [int OH_IPCParcel_WriteString(OHIPCParcel \*parcel, const char \*str)](#oh_ipcparcel_writestring) | - | Writes a string including a string terminator to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- This function must be used in pairs with [OH_IPCParcel_ReadString()](capi-ipc-cparcel-h.md#oh_ipcparcel_readstring). <br>- Calling sequence: First call **OH_IPCParcel_WriteString()** to write data, and then call [OH_IPCParcel_ReadString()](capi-ipc-cparcel-h.md#oh_ipcparcel_readstring) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- The string data is serialized and stored in the **Parcel** object. No manual memory management is required by the caller. <br>- Note: The string must be encoded in valid UTF-8 or ASCII. |
| [const char\* OH_IPCParcel_ReadString(const OHIPCParcel \*parcel)](#oh_ipcparcel_readstring) | - | Reads a string from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. You can obtain the length of the string from **strlen**. <br>- This function must be used in pairs with [OH_IPCParcel_WriteString()](capi-ipc-cparcel-h.md#oh_ipcparcel_writestring). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. <br>- The memory of the returned string is managed by the **Parcel** object, so the caller does not need to free it. <br>- The validity of the string is bound to the **Parcel** object. Once the object is destroyed, the string becomes invalid. |
| [int OH_IPCParcel_WriteBuffer(OHIPCParcel \*parcel, const uint8_t \*buffer, int32_t len)](#oh_ipcparcel_writebuffer) | - | Writes data of the specified length from the memory to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as writing binary data, image data, custom structures, and shared memory content. <br>- This function must be used in pairs with [OH_IPCParcel_ReadBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_readbuffer). <br>- Calling sequence: First call **OH_IPCParcel_WriteBuffer()** to write data, and then call [OH_IPCParcel_ReadBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_readbuffer) to read data on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- The memory data is serialized and stored in the **Parcel** object. <br>- The buffer must have sufficient memory space allocated in advance, and the memory must be valid. If this parameter is null, a parameter error is returned. <br>- After the write operation is completed, the buffer memory is managed by the caller, and the parcel stores a data copy. The caller can release the buffer. |
| [const uint8_t\* OH_IPCParcel_ReadBuffer(const OHIPCParcel \*parcel, int32_t len)](#oh_ipcparcel_readbuffer) | - | Reads memory information of the specified length from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as reading binary data, image data, custom structures, and shared memory content. <br>- This function must be used in pairs with [OH_IPCParcel_WriteBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_writebuffer). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect. <br>- This function returns a pointer to the internal data of the **Parcel** object. <br>- The returned memory is managed by the **Parcel** object, so the caller does not need to free it. <br>- Lifecycle: The data validity is bound to the **Parcel** object. After the object is destroyed, the data becomes invalid. |
| [int OH_IPCParcel_WriteRemoteStub(OHIPCParcel \*parcel, const OHIPCRemoteStub \*stub)](#oh_ipcparcel_writeremotestub) | - | Writes an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing service objects across processes, implementing remote calls in an IPC server, and sharing service objects. <br>- This function must be used in pairs with [OH_IPCParcel_ReadRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremotestub). <br>- Calling sequence: First call **OH_IPCParcel_WriteRemoteStub()** to write the **Stub** object, and then call [OH_IPCParcel_ReadRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremotestub) to read it on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- The reference information of the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is written into the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object, and the write position is automatically advanced. <br>- The reference information of the **Stub** object is serialized and stored. <br>- Object validity: **stub** must not be null and must be a valid pointer to an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object; otherwise, a parameter error is returned. <br>- Reference management: After the write operation, the reference count of the **Stub** object increases. Ensure that the lifecycle of the **Stub** object is long enough. |
| [OHIPCRemoteStub\* OH_IPCParcel_ReadRemoteStub(const OHIPCParcel \*parcel)](#oh_ipcparcel_readremotestub) | - | Reads the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving service objects across processes, implementing remote calls in an IPC server, and sharing service objects. <br>- This function must be used in pairs with [OH_IPCParcel_WriteRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeremotestub). <br>- If they are not used in pairs in the sequence in which data is written to the parcel, the receiving device will fail to obtain the correct reference to the **Stub** object, affecting the establishment of IPC. <br>- The reference information of the **Stub** object is read from the current read position. The read position is automatically moved backward. <br>- The pointer to the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is returned. <br>- The lifecycle of the pointer to the **Stub** object is managed by the IPC framework. The caller does not need to manually destroy it. Ensure that the corresponding **Parcel** object is valid during use. <br>- On the receiving device, use this method to obtain the **Stub** object passed by the server to establish IPC. |
| [int OH_IPCParcel_WriteRemoteProxy(OHIPCParcel \*parcel, const OHIPCRemoteProxy \*proxy)](#oh_ipcparcel_writeremoteproxy) | - | Writes an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing proxy objects across processes, implementing remote calls in an IPC client, and sharing proxy objects. <br>- This function must be used in pairs with [OH_IPCParcel_ReadRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremoteproxy). <br>- Calling sequence: First call **OH_IPCParcel_WriteRemoteProxy()** to write the **Proxy** object, and then call [OH_IPCParcel_ReadRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremoteproxy) to read it on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- This function writes the reference information of the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object to the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- The reference information of the **Proxy** object is serialized and stored. <br>- Object validity: **proxy** must not be null and must be a valid pointer to an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object; otherwise, a parameter error is returned. <br>- Reference management: After the write operation, the reference count of the **Proxy** object increases. Ensure that the lifecycle of the **Proxy** object is long enough. |
| [OHIPCRemoteProxy\* OH_IPCParcel_ReadRemoteProxy(const OHIPCParcel \*parcel)](#oh_ipcparcel_readremoteproxy) | - | Reads the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving proxy objects across processes, implementing remote calls in an IPC client, and sharing proxy objects. <br>- This function must be used in pairs with [OH_IPCParcel_WriteRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeremoteproxy). <br>- If the functions are not called in the correct sequence or the calls are not properly paired, the receiving device may fail to correctly obtain the reference to the **Proxy** object, which will affect the establishment of IPC. <br>- The reference information of the **Proxy** object is read from the current read position. <br>- The pointer to the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object is returned. <br>- The lifecycle of the pointer to the **Proxy** object is managed by the IPC framework. The caller does not need to manually destroy it. Ensure that the corresponding **Parcel** object is valid during use. |
| [int OH_IPCParcel_WriteFileDescriptor(OHIPCParcel \*parcel, int32_t fd)](#oh_ipcparcel_writefiledescriptor) | - | Writes a file descriptor to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing file handles across processes, shared memory file descriptors, and pipe file descriptors. <br>- This function must be used in pairs with [OH_IPCParcel_ReadFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfiledescriptor). <br>- Calling sequence: First call **OH_IPCParcel_WriteFileDescriptor()** to write the file descriptor, and then call [OH_IPCParcel_ReadFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfiledescriptor) to read it on the receiving device. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- This function writes a copy of the file descriptor to the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- The file descriptor information is serialized and stored. <br>- File descriptor validity: **fd** must be a valid non-negative integer. <br>- Resource management: After the write operation is complete, the original file descriptor is still managed by the caller and needs to be closed by the caller. <br>- Permission transfer: The file descriptor obtained by the receiving device inherits the access permission of the original file descriptor. <br>- System restriction: File descriptor transfer is subject to system restriction, and some special file descriptors may not be transferred. |
| [int OH_IPCParcel_ReadFileDescriptor(const OHIPCParcel \*parcel, int32_t \*fd)](#oh_ipcparcel_readfiledescriptor) | - | Reads a file descriptor from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving file handles across processes, shared memory file descriptors, and pipe file descriptors. <br>- This function must be used in pairs with [OH_IPCParcel_WriteFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_writefiledescriptor). <br>- If the functions are not called in sequence or the calls are not properly paired, the receiving device cannot obtain the correct file descriptor, affecting cross-process file sharing and access. <br>- A new valid file descriptor is returned. <br>- The new file descriptor points to the same resource as the original file and inherits the access permissions of the original file descriptor. <br>- The read file descriptor must be managed by the receiver and closed after use. <br>- The returned file descriptor should be checked for validity (non-negative value). <br>- The lifecycle of the file descriptor is independent of the **Parcel** object. |
| [int OH_IPCParcel_Append(OHIPCParcel \*parcel, const OHIPCParcel \*data)](#oh_ipcparcel_append) | - | Appends data to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as merging data from multiple parcels, packet assembly, and merging data written in segments. <br>- The data from the source [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object(specified by **data**) is copied and appended to the current write position of the target [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object(specified by **parcel**). <br>- The read position and the content of the source [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object remain unchanged. <br>- The size of appended data cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- The memory for the appended data is managed by the target [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. <br>- Neither the **parcel** nor the **data** parameter can be null. Otherwise, a parameter error is returned. <br>- Both parameters must be valid objects created by [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create). |
| [int OH_IPCParcel_WriteInterfaceToken(OHIPCParcel \*parcel, const char \*token)](#oh_ipcparcel_writeinterfacetoken) | - | Writes an interface token to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for interface identity verification. This function is commonly used in security verification scenarios in IPC, such as preventing malicious processes from sending forged requests, ensuring that messages are sent to the correct service API, and distinguishing different API calls in multi-API services. <br>- This function must be used in pairs with [OH_IPCParcel_ReadInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_readinterfacetoken). <br>- Calling sequence: Call **OH_IPCParcel_WriteInterfaceToken()** to write the interface token, and then call [OH_IPCParcel_ReadInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_readinterfacetoken) on the receiving device to read and verify it. <br>- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)). <br>- The interface token data is serialized and stored in the **Parcel** object. <br>- You are advised to write the interface token before writing other request data. |
| [int OH_IPCParcel_ReadInterfaceToken(const OHIPCParcel \*parcel, char \*\*token, int32_t \*len, OH_IPC_MemAllocator allocator)](#oh_ipcparcel_readinterfacetoken) | - | Reads an interface token from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for interface identity verification. <br>- This function must be used in pairs with [OH_IPCParcel_WriteInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeinterfacetoken). <br>- If the functions are not called in the correct sequence or are not used in pairs, the interface identity verification will fail, and the request may be rejected or sent to the wrong interface. <br>- You are advised to verify the interface token before processing requests. <br>- The memory for **token** is allocated by the allocator provided by the user, which must be freed after use. <br>- Even if the function call fails, you should still check whether **token** is not null and release it after use. Otherwise, memory leaks may occur. <br>- The address and length of the interface token are returned. |

## Function description

### OH_IPC_MemAllocator()

```c
typedef void* (*OH_IPC_MemAllocator)(int32_t len)
```

**Description**

Defines the type of a memory allocation function, which is used to customize the memory allocation policy for IPC. This method is commonly used in scenarios that require special memory management, such as shared memory transmission, memory pool management, and limiting memory usage.

<!--Device-typedef void* (*OH_IPC_MemAllocator)(int32_t len)--><!--Device-typedef void* (*OH_IPC_MemAllocator)(int32_t len)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| int32_t len | Length of the memory to allocate, in bytes. The value must be greater than 0. |

**Returns**:

| Type | Description |
| -- | -- |
| void\* | <ul> <li>Returns the address of the memory allocated if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCParcel_Create()

```c
OHIPCParcel* OH_IPCParcel_Create(void)
```

**Description**

Creates an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for data serialization in IPC.<br>

- An [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object is allocated and initialized in memory.<br>
- The object is initially empty, and its serializable size must not exceed 204,800 bytes.<br>
- Concurrent access to the same object from multiple threads is not supported.<br>
- Typical usage flow: **OH_IPCParcel_Create()** → Data read/write operations → [OH_IPCParcel_Destroy()](capi-ipc-cparcel-h.md#oh_ipcparcel_destroy)

<!--Device-OHIPCParcel* OH_IPCParcel_Create(void)--><!--Device-OHIPCParcel* OH_IPCParcel_Create(void)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Resource release**: [OH_IPCParcel_Destroy()](#oh_ipcparcel_destroy)

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCParcel\*](capi-ohipcparcel-ohipcparcel.md) | <ul> <li>Returns the pointer to the **OHIPCParcel** object if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCParcel_Destroy()

```c
void OH_IPCParcel_Destroy(OHIPCParcel *parcel)
```

**Description**

Destroys an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- The memory buffer occupied by the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object is released.<br>
- All data in the object is cleared and the memory occupied by the object is released.<br>
- Before calling this function, ensure that no other thread is using the object to be destroyed.<br>
- After calling this function, you are advised to set the pointer to **NULL** to avoid dangling pointers.<br>
- This function must be used in pairs with [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create).<br>
- Ensure that all required data has been read for the object before destroying the object.<br>
- Only objects created by calling [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create) can be destroyed. After an object is destroyed, it cannot be accessed anymore. Do not call this function multiple times for the same object.

<!--Device-void OH_IPCParcel_Destroy(OHIPCParcel *parcel)--><!--Device-void OH_IPCParcel_Destroy(OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the **OHIPCParcel** object to be destroyed. It cannot be null. |

### OH_IPCParcel_GetDataSize()

```c
int OH_IPCParcel_GetDataSize(const OHIPCParcel *parcel)
```

**Description**

Obtains the data size of an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as monitoring data transmission progress, checking whether the size limit of serialized data for IPC has been exceeded, and debugging data read/write processes.<br>

- This function calculates the total number of bytes of data that has been written to the **Parcel** object.<br>
- After this function is called, the read/write position or the data content of the **Parcel** object is not changed.

<!--Device-int OH_IPCParcel_GetDataSize(const OHIPCParcel *parcel)--><!--Device-int OH_IPCParcel_GetDataSize(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Total size of data that has been written to the **Parcel** object, in bytes. If the parameter is invalid, **-1** is returned. </li> </ul> |

### OH_IPCParcel_GetWritableBytes()

```c
int OH_IPCParcel_GetWritableBytes(const OHIPCParcel *parcel)
```

**Description**

Obtains the number of bytes that can be written to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as checking whether there is enough space to write more data, preventing write overflow, and performing pre-checks before batch writes.<br>

- This function calculates the size of the remaining writable space in the **Parcel** object.<br>
- After this function is called, the read/write position or the data content of the **Parcel** object is not changed.

<!--Device-int OH_IPCParcel_GetWritableBytes(const OHIPCParcel *parcel)--><!--Device-int OH_IPCParcel_GetWritableBytes(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Size of data that can be written to the object, in bytes. If the parameter is invalid, **-1** is returned. </li> </ul> |

### OH_IPCParcel_GetReadableBytes()

```c
int OH_IPCParcel_GetReadableBytes(const OHIPCParcel *parcel)
```

**Description**

Obtains the number of remaining bytes that can be read from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as checking how much data is available to read, reading data cyclically, and debugging the data reading process.<br>

- This function calculates the number of bytes of unread data in the **Parcel** object.<br>
- After this function is called, the read/write position or the data content of the **Parcel** object is not changed.

<!--Device-int OH_IPCParcel_GetReadableBytes(const OHIPCParcel *parcel)--><!--Device-int OH_IPCParcel_GetReadableBytes(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Size of data that can be read from the object, in bytes. If the parameter is invalid, **-1** is returned. </li> </ul> |

### OH_IPCParcel_GetReadPosition()

```c
int OH_IPCParcel_GetReadPosition(const OHIPCParcel *parcel)
```

**Description**

Obtains the position where data is read in an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as recording the read position for later restoration, working with [OH_IPCParcel_RewindReadPosition()](capi-ipc-cparcel-h.md#oh_ipcparcel_rewindreadposition) to enable repeated reads, and debugging the data reading progress.<br>

- This function returns the current read position of the **Parcel** object.<br>
- After this function is called, the read/write position or the data content of the **Parcel** object is not changed.

<!--Device-int OH_IPCParcel_GetReadPosition(const OHIPCParcel *parcel)--><!--Device-int OH_IPCParcel_GetReadPosition(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Current read position, in bytes. If the parameter is invalid, **-1** is returned. </li> </ul> |

### OH_IPCParcel_GetWritePosition()

```c
int OH_IPCParcel_GetWritePosition(const OHIPCParcel *parcel)
```

**Description**

Obtains the position where data is written in an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as recording the write position, working with [OH_IPCParcel_RewindWritePosition()](capi-ipc-cparcel-h.md#oh_ipcparcel_rewindwriteposition) to correct write errors, and debugging the data write progress.<br>

- This function returns the current write position of the **Parcel** object.<br>
- After this function is called, the read/write position or the data content of the **Parcel** object is not changed.

<!--Device-int OH_IPCParcel_GetWritePosition(const OHIPCParcel *parcel)--><!--Device-int OH_IPCParcel_GetWritePosition(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Current write position, in bytes. If the parameter is invalid, **-1** is returned. </li> </ul> |

### OH_IPCParcel_RewindReadPosition()

```c
int OH_IPCParcel_RewindReadPosition(OHIPCParcel *parcel, uint32_t newReadPos)
```

**Description**

Resets the read position of the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object to the specified position. This function is commonly used in scenarios where data needs to be parsed repeatedly.<br>

- The read pointer is moved to the position specified by **newReadPos**. This position must be within the range of [0, current data size].<br>
- The read data remains unchanged.<br>
- Subsequent read operations start from the new position.

<!--Device-int OH_IPCParcel_RewindReadPosition(OHIPCParcel *parcel, uint32_t newReadPos)--><!--Device-int OH_IPCParcel_RewindReadPosition(OHIPCParcel *parcel, uint32_t newReadPos)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint32_t newReadPos | New position to read data, in bytes. The value ranges from 0 to the current data size. If the value is out of range, the **OH_IPC_CHECK_PARAM_ERROR** error is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found. </li> </ul> |

### OH_IPCParcel_RewindWritePosition()

```c
int OH_IPCParcel_RewindWritePosition(OHIPCParcel *parcel, uint32_t newWritePos)
```

**Description**

Resets the write position of the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object to the specified position. This function is usually used in scenarios where data errors need to be corrected after data is written, data needs to be rewritten by segment, or some write operations need to be canceled.<br>

- The write pointer is moved to the position specified by **newWritePos**. This position must be within the range of [0, current data size].<br>
- Resetting the position may cause some data to be overwritten or invalidated. Use this function with caution.<br>
- Subsequent write operations start from the new position.<br>
- Resetting the write position does not affect the read position.

<!--Device-int OH_IPCParcel_RewindWritePosition(OHIPCParcel *parcel, uint32_t newWritePos)--><!--Device-int OH_IPCParcel_RewindWritePosition(OHIPCParcel *parcel, uint32_t newWritePos)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint32_t newWritePos | New position to write data, in bytes. The value ranges from 0 to the current data size. If the value is out of range, the **OH_IPC_CHECK_PARAM_ERROR** error is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found. </li> </ul> |

### OH_IPCParcel_WriteInt8()

```c
int OH_IPCParcel_WriteInt8(OHIPCParcel *parcel, int8_t value)
```

**Description**

Writes an int8_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint8).<br>
- Calling sequence: First call **OH_IPCParcel_WriteInt8()** to write data, and then call [OH_IPCParcel_ReadInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint8) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteInt8(OHIPCParcel *parcel, int8_t value)--><!--Device-int OH_IPCParcel_WriteInt8(OHIPCParcel *parcel, int8_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int8_t value | int8_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadInt8()

```c
int OH_IPCParcel_ReadInt8(const OHIPCParcel *parcel, int8_t *value)
```

**Description**

Reads an int8_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteInt8()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint8).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadInt8(const OHIPCParcel *parcel, int8_t *value)--><!--Device-int OH_IPCParcel_ReadInt8(const OHIPCParcel *parcel, int8_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int8_t \*value | Pointer to store the read int8_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteInt16()

```c
int OH_IPCParcel_WriteInt16(OHIPCParcel *parcel, int16_t value)
```

**Description**

Writes an int16_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint16).<br>
- Calling sequence: First call **OH_IPCParcel_WriteInt16()** to write data, and then call [OH_IPCParcel_ReadInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint16) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteInt16(OHIPCParcel *parcel, int16_t value)--><!--Device-int OH_IPCParcel_WriteInt16(OHIPCParcel *parcel, int16_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int16_t value | int16_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadInt16()

```c
int OH_IPCParcel_ReadInt16(const OHIPCParcel *parcel, int16_t *value)
```

**Description**

Reads an int16_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteInt16()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint16).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadInt16(const OHIPCParcel *parcel, int16_t *value)--><!--Device-int OH_IPCParcel_ReadInt16(const OHIPCParcel *parcel, int16_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int16_t \*value | Pointer to store the read int16_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteInt32()

```c
int OH_IPCParcel_WriteInt32(OHIPCParcel *parcel, int32_t value)
```

**Description**

Writes an int32_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint32).<br>
- Calling sequence: First call **OH_IPCParcel_WriteInt32()** to write data, and then call [OH_IPCParcel_ReadInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint32) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteInt32(OHIPCParcel *parcel, int32_t value)--><!--Device-int OH_IPCParcel_WriteInt32(OHIPCParcel *parcel, int32_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int32_t value | int32_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadInt32()

```c
int OH_IPCParcel_ReadInt32(const OHIPCParcel *parcel, int32_t *value)
```

**Description**

Reads an int32_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteInt32()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint32).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadInt32(const OHIPCParcel *parcel, int32_t *value)--><!--Device-int OH_IPCParcel_ReadInt32(const OHIPCParcel *parcel, int32_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int32_t \*value | Pointer to store the read int32_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteInt64()

```c
int OH_IPCParcel_WriteInt64(OHIPCParcel *parcel, int64_t value)
```

**Description**

Writes an int64_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint64).<br>
- Calling sequence: First call **OH_IPCParcel_WriteInt64()** to write data, and then call [OH_IPCParcel_ReadInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readint64) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteInt64(OHIPCParcel *parcel, int64_t value)--><!--Device-int OH_IPCParcel_WriteInt64(OHIPCParcel *parcel, int64_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int64_t value | int64_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadInt64()

```c
int OH_IPCParcel_ReadInt64(const OHIPCParcel *parcel, int64_t *value)
```

**Description**

Reads an int64_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteInt64()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeint64).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadInt64(const OHIPCParcel *parcel, int64_t *value)--><!--Device-int OH_IPCParcel_ReadInt64(const OHIPCParcel *parcel, int64_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int64_t \*value | Pointer to store the read int64_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteUint8()

```c
int OH_IPCParcel_WriteUint8(OHIPCParcel *parcel, uint8_t value)
```

**Description**

Writes a uint8_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint8).<br>
- Calling sequence: First call **OH_IPCParcel_WriteUint8()** to write data, and then call [OH_IPCParcel_ReadUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint8) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteUint8(OHIPCParcel *parcel, uint8_t value)--><!--Device-int OH_IPCParcel_WriteUint8(OHIPCParcel *parcel, uint8_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint8_t value | uint8_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadUint8()

```c
int OH_IPCParcel_ReadUint8(const OHIPCParcel *parcel, uint8_t *value)
```

**Description**

Reads a uint8_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteUint8()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint8).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadUint8(const OHIPCParcel *parcel, uint8_t *value)--><!--Device-int OH_IPCParcel_ReadUint8(const OHIPCParcel *parcel, uint8_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint8_t \*value | Pointer to store the read uint8_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteUint16()

```c
int OH_IPCParcel_WriteUint16(OHIPCParcel *parcel, uint16_t value)
```

**Description**

Writes a uint16_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint16).<br>
- Calling sequence: First call **OH_IPCParcel_WriteUint16()** to write data, and then call [OH_IPCParcel_ReadUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint16) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteUint16(OHIPCParcel *parcel, uint16_t value)--><!--Device-int OH_IPCParcel_WriteUint16(OHIPCParcel *parcel, uint16_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint16_t value | uint16_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadUint16()

```c
int OH_IPCParcel_ReadUint16(const OHIPCParcel *parcel, uint16_t *value)
```

**Description**

Reads a uint16_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteUint16()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint16).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadUint16(const OHIPCParcel *parcel, uint16_t *value)--><!--Device-int OH_IPCParcel_ReadUint16(const OHIPCParcel *parcel, uint16_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint16_t \*value | Pointer to store the read uint16_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteUint32()

```c
int OH_IPCParcel_WriteUint32(OHIPCParcel *parcel, uint32_t value)
```

**Description**

Writes a uint32_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint32).<br>
- Calling sequence: First call **OH_IPCParcel_WriteUint32()** to write data, and then call [OH_IPCParcel_ReadUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint32) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteUint32(OHIPCParcel *parcel, uint32_t value)--><!--Device-int OH_IPCParcel_WriteUint32(OHIPCParcel *parcel, uint32_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint32_t value | uint32_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadUint32()

```c
int OH_IPCParcel_ReadUint32(const OHIPCParcel *parcel, uint32_t *value)
```

**Description**

Reads a uint32_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteUint32()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint32).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadUint32(const OHIPCParcel *parcel, uint32_t *value)--><!--Device-int OH_IPCParcel_ReadUint32(const OHIPCParcel *parcel, uint32_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint32_t \*value | Pointer to store the read uint32_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteUint64()

```c
int OH_IPCParcel_WriteUint64(OHIPCParcel *parcel, uint64_t value)
```

**Description**

Writes a uint64_t value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint64).<br>
- Calling sequence: First call **OH_IPCParcel_WriteUint64()** to write data, and then call [OH_IPCParcel_ReadUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_readuint64) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteUint64(OHIPCParcel *parcel, uint64_t value)--><!--Device-int OH_IPCParcel_WriteUint64(OHIPCParcel *parcel, uint64_t value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint64_t value | uint64_t data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadUint64()

```c
int OH_IPCParcel_ReadUint64(const OHIPCParcel *parcel, uint64_t *value)
```

**Description**

Reads a uint64_t value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteUint64()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeuint64).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadUint64(const OHIPCParcel *parcel, uint64_t *value)--><!--Device-int OH_IPCParcel_ReadUint64(const OHIPCParcel *parcel, uint64_t *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| uint64_t \*value | Pointer to store the read uint64_t data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteFloat()

```c
int OH_IPCParcel_WriteFloat(OHIPCParcel *parcel, float value)
```

**Description**

Writes a float value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfloat).<br>
- Calling sequence: First call **OH_IPCParcel_WriteFloat()** to write data, and then call [OH_IPCParcel_ReadFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfloat) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteFloat(OHIPCParcel *parcel, float value)--><!--Device-int OH_IPCParcel_WriteFloat(OHIPCParcel *parcel, float value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| float value | float data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadFloat()

```c
int OH_IPCParcel_ReadFloat(const OHIPCParcel *parcel, float *value)
```

**Description**

Reads a float value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteFloat()](capi-ipc-cparcel-h.md#oh_ipcparcel_writefloat).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadFloat(const OHIPCParcel *parcel, float *value)--><!--Device-int OH_IPCParcel_ReadFloat(const OHIPCParcel *parcel, float *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| float \*value | Pointer to store the read float data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteDouble()

```c
int OH_IPCParcel_WriteDouble(OHIPCParcel *parcel, double value)
```

**Description**

Writes a double value to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_readdouble).<br>
- Calling sequence: First call **OH_IPCParcel_WriteDouble()** to write data, and then call [OH_IPCParcel_ReadDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_readdouble) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).

<!--Device-int OH_IPCParcel_WriteDouble(OHIPCParcel *parcel, double value)--><!--Device-int OH_IPCParcel_WriteDouble(OHIPCParcel *parcel, double value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| double value | double data value to be written, which is used for IPC data serialization. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadDouble()

```c
int OH_IPCParcel_ReadDouble(const OHIPCParcel *parcel, double *value)
```

**Description**

Reads a double value from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteDouble()](capi-ipc-cparcel-h.md#oh_ipcparcel_writedouble).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.

<!--Device-int OH_IPCParcel_ReadDouble(const OHIPCParcel *parcel, double *value)--><!--Device-int OH_IPCParcel_ReadDouble(const OHIPCParcel *parcel, double *value)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| double \*value | Pointer to store the read double data. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_WriteString()

```c
int OH_IPCParcel_WriteString(OHIPCParcel *parcel, const char *str)
```

**Description**

Writes a string including a string terminator to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadString()](capi-ipc-cparcel-h.md#oh_ipcparcel_readstring).<br>
- Calling sequence: First call **OH_IPCParcel_WriteString()** to write data, and then call [OH_IPCParcel_ReadString()](capi-ipc-cparcel-h.md#oh_ipcparcel_readstring) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- The string data is serialized and stored in the **Parcel** object. No manual memory management is required by the caller.<br>
- Note: The string must be encoded in valid UTF-8 or ASCII.

<!--Device-int OH_IPCParcel_WriteString(OHIPCParcel *parcel, const char *str)--><!--Device-int OH_IPCParcel_WriteString(OHIPCParcel *parcel, const char *str)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| const char \*str | Pointer to the string to write, which is used for string data transmission in IPC communication. It cannot be null. The length range is [0, 204800], in bytes, excluding the null terminator. The length of the data that is actually written is 1 byte longer. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadString()

```c
const char* OH_IPCParcel_ReadString(const OHIPCParcel *parcel)
```

**Description**

Reads a string from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. You can obtain the length of the string from **strlen**.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteString()](capi-ipc-cparcel-h.md#oh_ipcparcel_writestring).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.<br>
- The memory of the returned string is managed by the **Parcel** object, so the caller does not need to free it.<br>
- The validity of the string is bound to the **Parcel** object. Once the object is destroyed, the string becomes invalid.

<!--Device-const char* OH_IPCParcel_ReadString(const OHIPCParcel *parcel)--><!--Device-const char* OH_IPCParcel_ReadString(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | <ul> <li>Returns the address of the string read if the operation is successful; returns **NULL** if the operation fails or invalid parameters are found. </li> </ul> |

### OH_IPCParcel_WriteBuffer()

```c
int OH_IPCParcel_WriteBuffer(OHIPCParcel *parcel, const uint8_t *buffer, int32_t len)
```

**Description**

Writes data of the specified length from the memory to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as writing binary data, image data, custom structures, and shared memory content.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_readbuffer).<br>
- Calling sequence: First call **OH_IPCParcel_WriteBuffer()** to write data, and then call [OH_IPCParcel_ReadBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_readbuffer) to read data on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- The memory data is serialized and stored in the **Parcel** object.<br>
- The buffer must have sufficient memory space allocated in advance, and the memory must be valid. If this parameter is null, a parameter error is returned.<br>
- After the write operation is completed, the buffer memory is managed by the caller, and the parcel stores a data copy. The caller can release the buffer.

<!--Device-int OH_IPCParcel_WriteBuffer(OHIPCParcel *parcel, const uint8_t *buffer, int32_t len)--><!--Device-int OH_IPCParcel_WriteBuffer(OHIPCParcel *parcel, const uint8_t *buffer, int32_t len)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| const uint8_t \*buffer | Start address of the data buffer to be written. It cannot be null. Sufficient memory space must be allocated for the buffer in advance. |
| int32_t len | Length of the data to be written, in bytes. The value range is [1, available writable bytes of the parcel]. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadBuffer()

```c
const uint8_t* OH_IPCParcel_ReadBuffer(const OHIPCParcel *parcel, int32_t len)
```

**Description**

Reads memory information of the specified length from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as reading binary data, image data, custom structures, and shared memory content.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteBuffer()](capi-ipc-cparcel-h.md#oh_ipcparcel_writebuffer).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the read operation will fail or the data will be incorrect.<br>
- This function returns a pointer to the internal data of the **Parcel** object.<br>
- The returned memory is managed by the **Parcel** object, so the caller does not need to free it.<br>
- Lifecycle: The data validity is bound to the **Parcel** object. After the object is destroyed, the data becomes invalid.

<!--Device-const uint8_t* OH_IPCParcel_ReadBuffer(const OHIPCParcel *parcel, int32_t len)--><!--Device-const uint8_t* OH_IPCParcel_ReadBuffer(const OHIPCParcel *parcel, int32_t len)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int32_t len | Length of data to be read, in bytes. The value range is [0, the number of remaining readable bytes in the parcel]. |

**Returns**:

| Type | Description |
| -- | -- |
| const uint8_t\* | <ul> <li>Returns the memory address read if the operation is successful; returns **NULL** if invalid parameters are found or **len** exceeds the readable length of **parcel**. </li> </ul> |

### OH_IPCParcel_WriteRemoteStub()

```c
int OH_IPCParcel_WriteRemoteStub(OHIPCParcel *parcel, const OHIPCRemoteStub *stub)
```

**Description**

Writes an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing service objects across processes, implementing remote calls in an IPC server, and sharing service objects.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremotestub).<br>
- Calling sequence: First call **OH_IPCParcel_WriteRemoteStub()** to write the **Stub** object, and then call [OH_IPCParcel_ReadRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremotestub) to read it on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- The reference information of the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is written into the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object, and the write position is automatically advanced.<br>
- The reference information of the **Stub** object is serialized and stored.<br>
- Object validity: **stub** must not be null and must be a valid pointer to an [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object; otherwise, a parameter error is returned.<br>
- Reference management: After the write operation, the reference count of the **Stub** object increases. Ensure that the lifecycle of the **Stub** object is long enough.

<!--Device-int OH_IPCParcel_WriteRemoteStub(OHIPCParcel *parcel, const OHIPCRemoteStub *stub)--><!--Device-int OH_IPCParcel_WriteRemoteStub(OHIPCParcel *parcel, const OHIPCRemoteStub *stub)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| [const OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) \*stub | Pointer to the **OHIPCRemoteStub** object to write. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadRemoteStub()

```c
OHIPCRemoteStub* OH_IPCParcel_ReadRemoteStub(const OHIPCParcel *parcel)
```

**Description**

Reads the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving service objects across processes, implementing remote calls in an IPC server, and sharing service objects.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteRemoteStub()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeremotestub).<br>
- If they are not used in pairs in the sequence in which data is written to the parcel, the receiving device will fail to obtain the correct reference to the **Stub** object, affecting the establishment of IPC.<br>
- The reference information of the **Stub** object is read from the current read position. The read position is automatically moved backward.<br>
- The pointer to the [OHIPCRemoteStub](capi-ohipcparcel-ohipcremotestub.md) object is returned.<br>
- The lifecycle of the pointer to the **Stub** object is managed by the IPC framework. The caller does not need to manually destroy it. Ensure that the corresponding **Parcel** object is valid during use.<br>
- On the receiving device, use this method to obtain the **Stub** object passed by the server to establish IPC.

<!--Device-OHIPCRemoteStub* OH_IPCParcel_ReadRemoteStub(const OHIPCParcel *parcel)--><!--Device-OHIPCRemoteStub* OH_IPCParcel_ReadRemoteStub(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCRemoteStub\*](capi-ohipcparcel-ohipcremotestub.md) | <ul> <li>Returns the pointer to the **OHIPCRemoteStub** object if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCParcel_WriteRemoteProxy()

```c
int OH_IPCParcel_WriteRemoteProxy(OHIPCParcel *parcel, const OHIPCRemoteProxy *proxy)
```

**Description**

Writes an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing proxy objects across processes, implementing remote calls in an IPC client, and sharing proxy objects.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremoteproxy).<br>
- Calling sequence: First call **OH_IPCParcel_WriteRemoteProxy()** to write the **Proxy** object, and then call [OH_IPCParcel_ReadRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_readremoteproxy) to read it on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- This function writes the reference information of the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object to the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>
- The reference information of the **Proxy** object is serialized and stored.<br>
- Object validity: **proxy** must not be null and must be a valid pointer to an [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object; otherwise, a parameter error is returned.<br>
- Reference management: After the write operation, the reference count of the **Proxy** object increases. Ensure that the lifecycle of the **Proxy** object is long enough.

<!--Device-int OH_IPCParcel_WriteRemoteProxy(OHIPCParcel *parcel, const OHIPCRemoteProxy *proxy)--><!--Device-int OH_IPCParcel_WriteRemoteProxy(OHIPCParcel *parcel, const OHIPCRemoteProxy *proxy)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| [const OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) \*proxy | Pointer to the **OHIPCRemoteProxy** object to write. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadRemoteProxy()

```c
OHIPCRemoteProxy* OH_IPCParcel_ReadRemoteProxy(const OHIPCParcel *parcel)
```

**Description**

Reads the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving proxy objects across processes, implementing remote calls in an IPC client, and sharing proxy objects.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteRemoteProxy()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeremoteproxy).<br>
- If the functions are not called in the correct sequence or the calls are not properly paired, the receiving device may fail to correctly obtain the reference to the **Proxy** object, which will affect the establishment of IPC.<br>
- The reference information of the **Proxy** object is read from the current read position.<br>
- The pointer to the [OHIPCRemoteProxy](capi-ohipcparcel-ohipcremoteproxy.md) object is returned.<br>
- The lifecycle of the pointer to the **Proxy** object is managed by the IPC framework. The caller does not need to manually destroy it. Ensure that the corresponding **Parcel** object is valid during use.

<!--Device-OHIPCRemoteProxy* OH_IPCParcel_ReadRemoteProxy(const OHIPCParcel *parcel)--><!--Device-OHIPCRemoteProxy* OH_IPCParcel_ReadRemoteProxy(const OHIPCParcel *parcel)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [OHIPCRemoteProxy\*](capi-ohipcparcel-ohipcremoteproxy.md) | <ul> <li>Returns the pointer to the **OHIPCRemoteProxy** object if the operation is successful; returns **NULL** otherwise. </li> </ul> |

### OH_IPCParcel_WriteFileDescriptor()

```c
int OH_IPCParcel_WriteFileDescriptor(OHIPCParcel *parcel, int32_t fd)
```

**Description**

Writes a file descriptor to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as passing file handles across processes, shared memory file descriptors, and pipe file descriptors.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfiledescriptor).<br>
- Calling sequence: First call **OH_IPCParcel_WriteFileDescriptor()** to write the file descriptor, and then call [OH_IPCParcel_ReadFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_readfiledescriptor) to read it on the receiving device.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- This function writes a copy of the file descriptor to the [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>
- The file descriptor information is serialized and stored.<br>
- File descriptor validity: **fd** must be a valid non-negative integer.<br>
- Resource management: After the write operation is complete, the original file descriptor is still managed by the caller and needs to be closed by the caller.<br>
- Permission transfer: The file descriptor obtained by the receiving device inherits the access permission of the original file descriptor.<br>
- System restriction: File descriptor transfer is subject to system restriction, and some special file descriptors may not be transferred.

<!--Device-int OH_IPCParcel_WriteFileDescriptor(OHIPCParcel *parcel, int32_t fd)--><!--Device-int OH_IPCParcel_WriteFileDescriptor(OHIPCParcel *parcel, int32_t fd)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int32_t fd | File descriptor to write. The value must be a valid file descriptor, which is a non-negative integer. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadFileDescriptor()

```c
int OH_IPCParcel_ReadFileDescriptor(const OHIPCParcel *parcel, int32_t *fd)
```

**Description**

Reads a file descriptor from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as receiving file handles across processes, shared memory file descriptors, and pipe file descriptors.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteFileDescriptor()](capi-ipc-cparcel-h.md#oh_ipcparcel_writefiledescriptor).<br>
- If the functions are not called in sequence or the calls are not properly paired, the receiving device cannot obtain the correct file descriptor, affecting cross-process file sharing and access.<br>
- A new valid file descriptor is returned.<br>
- The new file descriptor points to the same resource as the original file and inherits the access permissions of the original file descriptor.<br>
- The read file descriptor must be managed by the receiver and closed after use.<br>
- The returned file descriptor should be checked for validity (non-negative value).<br>
- The lifecycle of the file descriptor is independent of the **Parcel** object.

<!--Device-int OH_IPCParcel_ReadFileDescriptor(const OHIPCParcel *parcel, int32_t *fd)--><!--Device-int OH_IPCParcel_ReadFileDescriptor(const OHIPCParcel *parcel, int32_t *fd)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| int32_t \*fd | Pointer to the file descriptor to read. It cannot be NULL. Before reading the file descriptor, ensure that valid file descriptor data has been written to the parcel. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |

### OH_IPCParcel_Append()

```c
int OH_IPCParcel_Append(OHIPCParcel *parcel, const OHIPCParcel *data)
```

**Description**

Appends data to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object. This function is commonly used in scenarios such as merging data from multiple parcels, packet assembly, and merging data written in segments.<br>

- The data from the source [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object(specified by **data**) is copied and appended to the current write position of the target [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object(specified by **parcel**).<br>
- The read position and the content of the source [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object remain unchanged.<br>
- The size of appended data cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- The memory for the appended data is managed by the target [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object.<br>
- Neither the **parcel** nor the **data** parameter can be null. Otherwise, a parameter error is returned.<br>
- Both parameters must be valid objects created by [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create).

<!--Device-int OH_IPCParcel_Append(OHIPCParcel *parcel, const OHIPCParcel *data)--><!--Device-int OH_IPCParcel_Append(OHIPCParcel *parcel, const OHIPCParcel *data)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*data | Pointer to data source **OHIPCParcel** object. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation fails. </li> </ul> |

### OH_IPCParcel_WriteInterfaceToken()

```c
int OH_IPCParcel_WriteInterfaceToken(OHIPCParcel *parcel, const char *token)
```

**Description**

Writes an interface token to an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for interface identity verification. This function is commonly used in security verification scenarios in IPC, such as preventing malicious processes from sending forged requests, ensuring that messages are sent to the correct service API, and distinguishing different API calls in multi-API services.<br>

- This function must be used in pairs with [OH_IPCParcel_ReadInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_readinterfacetoken).<br>
- Calling sequence: Call **OH_IPCParcel_WriteInterfaceToken()** to write the interface token, and then call [OH_IPCParcel_ReadInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_readinterfacetoken) on the receiving device to read and verify it.<br>
- The size of data written cannot exceed the total size of serialized data for IPC(see [OH_IPCParcel_Create()](capi-ipc-cparcel-h.md#oh_ipcparcel_create)).<br>
- The interface token data is serialized and stored in the **Parcel** object.<br>
- You are advised to write the interface token before writing other request data.

<!--Device-int OH_IPCParcel_WriteInterfaceToken(OHIPCParcel *parcel, const char *token)--><!--Device-int OH_IPCParcel_WriteInterfaceToken(OHIPCParcel *parcel, const char *token)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| const char \*token | Pointer to the interface token to write. It cannot be null. The interface token is usually the fully qualified name or a unique identifier string of an interface, and is used for interface identity verification. The string length is in the range of (0, remaining writable space of the parcel], in bytes. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_WRITE_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the data write operation fails. </li> </ul> |

### OH_IPCParcel_ReadInterfaceToken()

```c
int OH_IPCParcel_ReadInterfaceToken(const OHIPCParcel *parcel, char **token, int32_t *len, OH_IPC_MemAllocator allocator)
```

**Description**

Reads an interface token from an [OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) object for interface identity verification.<br>

- This function must be used in pairs with [OH_IPCParcel_WriteInterfaceToken()](capi-ipc-cparcel-h.md#oh_ipcparcel_writeinterfacetoken).<br>
- If the functions are not called in the correct sequence or are not used in pairs, the interface identity verification will fail, and the request may be rejected or sent to the wrong interface.<br>
- You are advised to verify the interface token before processing requests.<br>
- The memory for **token** is allocated by the allocator provided by the user, which must be freed after use.<br>
- Even if the function call fails, you should still check whether **token** is not null and release it after use. Otherwise, memory leaks may occur.<br>
- The address and length of the interface token are returned.

<!--Device-int OH_IPCParcel_ReadInterfaceToken(const OHIPCParcel *parcel, char **token, int32_t *len, OH_IPC_MemAllocator allocator)--><!--Device-int OH_IPCParcel_ReadInterfaceToken(const OHIPCParcel *parcel, char **token, int32_t *len, OH_IPC_MemAllocator allocator)-End-->

**System capability**: SystemCapability.Communication.IPC.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OHIPCParcel](capi-ohipcparcel-ohipcparcel.md) \*parcel | Pointer to the target **OHIPCParcel** object. It cannot be null. |
| char \*\*token | Pointer to the address of the memory for storing the interface token. The memory is allocated by the allocator provided by the user and needs to be released. This pointer cannot be null. |
| int32_t \*len | Pointer to the length of the interface token read, including the terminator, in bytes. It cannot be null. |
| [OH_IPC_MemAllocator](capi-ipc-cparcel-h.md#oh_ipc_memallocator) allocator | Memory allocator specified by the user for allocating memory for **token**. It cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| int | <ul> <li>Returns [OH_IPC_SUCCESS](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the operation is successful.</li> <li>Returns [OH_IPC_CHECK_PARAM_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if invalid parameters are found.</li> <li>Returns [OH_IPC_PARCEL_READ_ERROR](capi-ipc-error-code-h.md#oh_ipc_errorcode) if the read operation fails. </li> </ul> |


