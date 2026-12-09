# native_audio_suite_download_manager.h(System API)

## Overview

Declare audio download manager related interfaces.

**Library**: libohaudiosuite.so

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Related module**: [OHAudioSuite](capi-audio-kit-ohaudiosuite.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_AudioSuite_DownloadStatusInfo(System API)](capi-ohaudiosuite-oh-audiosuite-downloadstatusinfo-sys.md) | OH_AudioSuite_DownloadStatusInfo | Define download status information structure.<br>**System API:** This is a system API. |
| [OH_AudioSuite_DownloadStatusInfoArray(System API)](capi-ohaudiosuite-oh-audiosuite-downloadstatusinfoarray-sys.md) | OH_AudioSuite_DownloadStatusInfoArray | Define download status information array structure.<br>**System API:** This is a system API. |
| [OH_AudioSuite_FeatureVersionInfo(System API)](capi-ohaudiosuite-oh-audiosuite-featureversioninfo-sys.md) | OH_AudioSuite_FeatureVersionInfo | Define feature version information structure.<br>**System API:** This is a system API. |
| [OH_AudioSuite_DownloadManagerStruct(System API)](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) | OH_AudioSuite_DownloadManager | Declare the audio download manager. The handle of audio download manager is used for download related functions.<br>**System API:** This is a system API. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_AudioSuite_DownloadCallback)(OH_AudioSuite_DownloadStatusInfoArray \*downloadStatusInfoArray)(System API)](#oh_audiosuite_downloadcallback) | OH_AudioSuite_DownloadCallback | Callback function for download status update.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_GetDownloadManager(OH_AudioSuite_DownloadManager \*\*downloadManager)(System API)](#oh_audiosuite_getdownloadmanager) | - | Get the audio download manager handle.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_RegisterDownloadCallback(OH_AudioSuite_DownloadManager \*downloadManager, const OH_AudioSuite_DownloadCallback \*callback)(System API)](#oh_audiosuite_registerdownloadcallback) | - | Register download status callback.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_UnregisterDownloadCallback(OH_AudioSuite_DownloadManager \*downloadManager, const OH_AudioSuite_DownloadCallback \*callback)(System API)](#oh_audiosuite_unregisterdownloadcallback) | - | Unregister download status callback.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_StartDownload(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName)(System API)](#oh_audiosuite_startdownload) | - | Start downloading a feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_PauseDownload(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName)(System API)](#oh_audiosuite_pausedownload) | - | Pause downloading a feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_CancelDownload(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName)(System API)](#oh_audiosuite_canceldownload) | - | Cancel downloading a feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_StartBackgroundDownload(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName)(System API)](#oh_audiosuite_startbackgrounddownload) | - | Start background downloading a feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_GetDownloadStatus(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName, OH_AudioSuite_DownloadStatusInfo \*status)(System API)](#oh_audiosuite_getdownloadstatus) | - | Get download status of a feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_UninstallCloudRom(OH_AudioSuite_DownloadManager \*downloadManager, const char \*featureName)(System API)](#oh_audiosuite_uninstallcloudrom) | - | Uninstall a downloaded feature.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_IsFeatureInstalled(OH_AudioSuite_DownloadManager \*downloadManager, const char \*\*featureNames, uint32_t count, bool \*installStatus, uint32_t installStatusSize)(System API)](#oh_audiosuite_isfeatureinstalled) | - | Obtains the feature installation statuses. If the operation is successful, the valid number of **installStatus** is **count**. If the operation fails, the valid number of **installStatus** is **0**.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_GetFeatureStatus(OH_AudioSuite_DownloadManager \*downloadManager, const char \*\*featureNames, uint32_t count, OH_AudioSuite_DownloadStatusInfo \*statusInfos, uint32_t statusInfosSize)(System API)](#oh_audiosuite_getfeaturestatus) | - | Obtains the current statuses of features. If the operation is successful, the valid number of **statusInfos** is **count**. If the operation fails, the valid number of **statusInfos** is **0**.<br>**System API:** This is a system API. |
| [int32_t OH_AudioSuite_GetNewVersionInfo(OH_AudioSuite_DownloadManager \*downloadManager, const char \*\*featureNames, uint32_t count, OH_AudioSuite_FeatureVersionInfo \*versionInfos, uint32_t versionInfosSize)(System API)](#oh_audiosuite_getnewversioninfo) | - | Obtains the new version information of features. If the operation is successful, the valid number of **versionInfos** is **count**. If the operation fails, the valid number of **versionInfos** is **0**.<br>**System API:** This is a system API. |

## Function description

### OH_AudioSuite_DownloadCallback()

```c
typedef void (*OH_AudioSuite_DownloadCallback)(OH_AudioSuite_DownloadStatusInfoArray *downloadStatusInfoArray)
```

**Description**

Callback function for download status update.

<!--Device-typedef void (*OH_AudioSuite_DownloadCallback)(OH_AudioSuite_DownloadStatusInfoArray *downloadStatusInfoArray)--><!--Device-typedef void (*OH_AudioSuite_DownloadCallback)(OH_AudioSuite_DownloadStatusInfoArray *downloadStatusInfoArray)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadStatusInfoArray](capi-ohaudiosuite-oh-audiosuite-downloadstatusinfoarray-sys.md) \*downloadStatusInfoArray | Pointer to array of download status information. |

### OH_AudioSuite_GetDownloadManager()

```c
int32_t OH_AudioSuite_GetDownloadManager(OH_AudioSuite_DownloadManager **downloadManager)
```

**Description**

Get the audio download manager handle.

<!--Device-int32_t OH_AudioSuite_GetDownloadManager(OH_AudioSuite_DownloadManager **downloadManager)--><!--Device-int32_t OH_AudioSuite_GetDownloadManager(OH_AudioSuite_DownloadManager **downloadManager)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*\*downloadManager | Pointer to receive the download manager handle. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager is nullptr.</li> </ul> |

### OH_AudioSuite_RegisterDownloadCallback()

```c
int32_t OH_AudioSuite_RegisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)
```

**Description**

Register download status callback.

<!--Device-int32_t OH_AudioSuite_RegisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)--><!--Device-int32_t OH_AudioSuite_RegisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| [const OH_AudioSuite_DownloadCallback](capi-native-audio-suite-download-manager-h-sys.md#oh_audiosuite_downloadcallback) \*callback | Callback function to receive download status updates. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or callback is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_UnregisterDownloadCallback()

```c
int32_t OH_AudioSuite_UnregisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)
```

**Description**

Unregister download status callback.

<!--Device-int32_t OH_AudioSuite_UnregisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)--><!--Device-int32_t OH_AudioSuite_UnregisterDownloadCallback(OH_AudioSuite_DownloadManager *downloadManager, const OH_AudioSuite_DownloadCallback *callback)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| [const OH_AudioSuite_DownloadCallback](capi-native-audio-suite-download-manager-h-sys.md#oh_audiosuite_downloadcallback) \*callback | Callback function to unregister. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or callback is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_StartDownload()

```c
int32_t OH_AudioSuite_StartDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)
```

**Description**

Start downloading a feature.

<!--Device-int32_t OH_AudioSuite_StartDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)--><!--Device-int32_t OH_AudioSuite_StartDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature to download. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or featureName is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_PauseDownload()

```c
int32_t OH_AudioSuite_PauseDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)
```

**Description**

Pause downloading a feature.

<!--Device-int32_t OH_AudioSuite_PauseDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)--><!--Device-int32_t OH_AudioSuite_PauseDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature to pause. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or featureName is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_CancelDownload()

```c
int32_t OH_AudioSuite_CancelDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)
```

**Description**

Cancel downloading a feature.

<!--Device-int32_t OH_AudioSuite_CancelDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)--><!--Device-int32_t OH_AudioSuite_CancelDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature to cancel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or featureName is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> <li>[AUDIOCOMMON_RESULT_ERROR_ILLEGAL_STATE](capi-native-audio-common-h.md#oh_audiocommon_result) If the current state does not allow cancellation.</li> </ul> |

### OH_AudioSuite_StartBackgroundDownload()

```c
int32_t OH_AudioSuite_StartBackgroundDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)
```

**Description**

Start background downloading a feature.

<!--Device-int32_t OH_AudioSuite_StartBackgroundDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)--><!--Device-int32_t OH_AudioSuite_StartBackgroundDownload(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature to download. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or featureName is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_GetDownloadStatus()

```c
int32_t OH_AudioSuite_GetDownloadStatus(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName, OH_AudioSuite_DownloadStatusInfo *status)
```

**Description**

Get download status of a feature.

<!--Device-int32_t OH_AudioSuite_GetDownloadStatus(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName, OH_AudioSuite_DownloadStatusInfo *status)--><!--Device-int32_t OH_AudioSuite_GetDownloadStatus(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName, OH_AudioSuite_DownloadStatusInfo *status)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature. |
| [OH_AudioSuite_DownloadStatusInfo](capi-ohaudiosuite-oh-audiosuite-downloadstatusinfo-sys.md) \*status | Pointer to receive download status information. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager, featureName or status is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_UninstallCloudRom()

```c
int32_t OH_AudioSuite_UninstallCloudRom(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)
```

**Description**

Uninstall a downloaded feature.

<!--Device-int32_t OH_AudioSuite_UninstallCloudRom(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)--><!--Device-int32_t OH_AudioSuite_UninstallCloudRom(OH_AudioSuite_DownloadManager *downloadManager, const char *featureName)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.0

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | Download manager handle. |
| const char \*featureName | Name of the feature to uninstall. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) If the execution is successful.</li> <li>202 if a non-system application calls this system API.</li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) If downloadManager or featureName is nullptr.</li> <li>[AUDIOCOMMON_RESULT_ERROR_SYSTEM](capi-native-audio-common-h.md#oh_audiocommon_result) If IPC communication fails or the operation fails.</li> </ul> |

### OH_AudioSuite_IsFeatureInstalled()

```c
int32_t OH_AudioSuite_IsFeatureInstalled(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, bool *installStatus, uint32_t installStatusSize)
```

**Description**

Obtains the feature installation statuses. If the operation is successful, the valid number of **installStatus** is **count**. If the operation fails, the valid number of **installStatus** is **0**.

<!--Device-int32_t OH_AudioSuite_IsFeatureInstalled(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, bool *installStatus, uint32_t installStatusSize)--><!--Device-int32_t OH_AudioSuite_IsFeatureInstalled(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, bool *installStatus, uint32_t installStatusSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.1

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | [in] Handle to the download manager. |
| const char \*\*featureNames | [in] Array of feature names. |
| uint32_t count | [in] Number of feature names in the **featureNames** array. The value range is [1, 5]. |
| bool \*installStatus | [out] Array of the installation statuses allocated by the caller. The value is of the Boolean type. The value is **true** indicates that the feature corresponding to the index of **featureNames** has been installed. The value **false** indicates that the feature has not been installed. |
| uint32_t installStatusSize | [in] Size of the **installStatus** array allocated by the caller. The value must be greater than or equal to that of **count**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the operation is successful. </li> <li>202 if the permission verification fails. A non-system application calls a system API. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) if a parameter is nullptr or invalid. Possible causes are as follows: <br>1. The **downloadManager** parameter is a null pointer. <br>2. The **featureNames** parameter is a null pointer. <br>3. The value of the **featureNames** parameter is a null pointer. <br>4. The **installStatus** parameter is a null pointer. <br>5. The value of the **count** parameter is **0** or greater than 5. <br>6. The value of **installStatusSize** is less than that of **count**. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SERVICE_DIED](capi-native-audio-common-h.md#oh_audiocommon_result) if IPC failed. </li> </ul> |

### OH_AudioSuite_GetFeatureStatus()

```c
int32_t OH_AudioSuite_GetFeatureStatus(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_DownloadStatusInfo *statusInfos, uint32_t statusInfosSize)
```

**Description**

Obtains the current statuses of features. If the operation is successful, the valid number of **statusInfos** is **count**. If the operation fails, the valid number of **statusInfos** is **0**.

<!--Device-int32_t OH_AudioSuite_GetFeatureStatus(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_DownloadStatusInfo *statusInfos, uint32_t statusInfosSize)--><!--Device-int32_t OH_AudioSuite_GetFeatureStatus(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_DownloadStatusInfo *statusInfos, uint32_t statusInfosSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.1

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | [in] Handle to the download manager. |
| const char \*\*featureNames | [in] Array of feature names. |
| uint32_t count | [in] Number of feature names in the **featureNames** array. The value range is [1, 5]. |
| [OH_AudioSuite_DownloadStatusInfo](capi-ohaudiosuite-oh-audiosuite-downloadstatusinfo-sys.md) \*statusInfos | [out] Array of feature statuses allocated by the caller. |
| uint32_t statusInfosSize | [in] Size of the **statusInfos** array allocated by the caller. The value must be greater than or equal to that of **count**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the operation is successful. </li> <li>202 if the permission verification fails. A non-system application calls a system API. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) if a parameter is nullptr or invalid. Possible causes are as follows: <br>1. The **downloadManager** parameter is a null pointer. <br>2. The **featureNames** parameter is a null pointer. <br>3. The value of the **featureNames** parameter is a null pointer. <br>4. The **statusInfos** parameter is a null pointer. <br>5. The value of the **count** parameter is **0** or greater than 5. <br>6. The value of **statusInfosSize** is less than that of **count**. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SERVICE_DIED](capi-native-audio-common-h.md#oh_audiocommon_result) if IPC failed. </li> </ul> |

### OH_AudioSuite_GetNewVersionInfo()

```c
int32_t OH_AudioSuite_GetNewVersionInfo(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_FeatureVersionInfo *versionInfos, uint32_t versionInfosSize)
```

**Description**

Obtains the new version information of features. If the operation is successful, the valid number of **versionInfos** is **count**. If the operation fails, the valid number of **versionInfos** is **0**.

<!--Device-int32_t OH_AudioSuite_GetNewVersionInfo(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_FeatureVersionInfo *versionInfos, uint32_t versionInfosSize)--><!--Device-int32_t OH_AudioSuite_GetNewVersionInfo(OH_AudioSuite_DownloadManager *downloadManager, const char **featureNames, uint32_t count, OH_AudioSuite_FeatureVersionInfo *versionInfos, uint32_t versionInfosSize)-End-->

**System capability**: SystemCapability.Multimedia.Audio.SuiteEngine

**Since**: 26.0.1

**System API:** This is a system API.

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_AudioSuite_DownloadManager](capi-ohaudiosuite-oh-audiosuite-downloadmanagerstruct-sys.md) \*downloadManager | [in] Handle to the download manager. |
| const char \*\*featureNames | [in] Array of feature names. |
| uint32_t count | [in] Number of feature names in the **featureNames** array. The value range is [1, 5]. |
| [OH_AudioSuite_FeatureVersionInfo](capi-ohaudiosuite-oh-audiosuite-featureversioninfo-sys.md) \*versionInfos | [out] Array of version information allocated by the caller. |
| uint32_t versionInfosSize | [in] Size of the version information allocated by the caller. The value must be greater than or equal to that of **count**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | <ul> <li>[AUDIOCOMMON_RESULT_SUCCESS](capi-native-audio-common-h.md#oh_audiocommon_result) if the operation is successful. </li> <li>202 if the permission verification fails. A non-system application calls a system API. </li> <li>[AUDIOCOMMON_RESULT_ERROR_INVALID_PARAM](capi-native-audio-common-h.md#oh_audiocommon_result) if a parameter is nullptr or invalid. Possible causes are as follows: <br>1. The **downloadManager** parameter is a null pointer. <br>2. The **featureNames** parameter is a null pointer. <br>3. The value of the **featureNames** parameter is a null pointer. <br>4. The **versionInfos** parameter is a null pointer. <br>5. The value of the **count** parameter is **0** or greater than 5. <br>6. The value of **versionInfosSize** is less than that of **count**. </li> <li>[AUDIOCOMMON_RESULT_ERROR_SERVICE_DIED](capi-native-audio-common-h.md#oh_audiocommon_result) if IPC failed. </li> <li>[AUDIOCOMMON_RESULT_ERROR_NETWORK_CONDITION_NOT_MET](capi-native-audio-common-h.md#oh_audiocommon_result) if the current network status is unavailable. </li> </ul> |


