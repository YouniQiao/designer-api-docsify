# timezone.h

## Overview

Provides the capability of obtaining time zone information.

**Library**: libohi18n.so

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Related module**: [i18n](capi-localization-kit-i18n.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [DateTimeRule](capi-i18n-datetimerule.md) | DateTimeRule | Defines the date and time rules to specify a date and time. |
| [InitialTimeZoneRule](capi-i18n-initialtimezonerule.md) | InitialTimeZoneRule | Defines the initial rule of a timezone which has no clear start time. |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md) | TimeArrayTimeZoneRule | Defines time zone rule defined by the start timestamp array. |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md) | AnnualTimeZoneRule | Defines the time zone rule that takes effect annually. |
| [TimeZoneRules](capi-i18n-timezonerules.md) | TimeZoneRules | A complete time zone rule includes the start time zone rule, time zone rule defined by the start timestamp array, and time zone rule that takes effect every year. It can comprehensively describe both the historical and future rules of a time zone. |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md) | TimeZoneRuleQuery | Used to input the query information and receive the query result. |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) | OH_i18n_TimeZone | Indicates a time zone object, which provides time zone-related capabilities, including time zone name translation, offset obtaining, and transition rule obtaining. |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) | OH_i18n_TimeZoneArray | Indicates the array of time zone objects, which provides the capability of querying the number of elements, accessing elements, and destroying elements. Arrays and the TimeZone objects in them are managed by the system in a unified manner. The caller does not need to release them one by one. |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) | OH_i18n_ZoneRules | Indicates a time zone rule object, which provides the capability of querying time zone change rules. |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) | OH_i18n_ZoneOffsetTransition | Indicates the time zone offset conversion object, which provides the capability of parsing time zone change rules. |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) | OH_i18n_StringArray | Indicates a character string array, which provides the capability of querying the number of elements, accessing elements, and destroying elements. Arrays and their character strings are managed by the system in a unified manner. The caller does not need to release them one by one. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [DateRuleType](#dateruletype) | DateRuleType | Enumerates the types of rules for defining dates. |
| [TimeRuleType](#timeruletype) | TimeRuleType | Enumerates the types of rules for defining time. |

### Macros

| Name | Description |
| -- | -- |
| MAX_YEAR_IN_ANNUAL_TIMEZONE_RULE 0x7fffffff | Indicates the maximum year when the rule takes effective in AnnualTimeZoneRule.<br>**Since**: 22 |

### Functions

| Name | Description |
| -- | -- |
| [I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char\* timeZoneID, TimeZoneRules\* rules)](#oh_i18n_gettimezonerules) | Obtains the timezone rules by timezone ID. |
| [I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfirststartfromtimearraytimezonerule) | Obtains the time when the TimeArrayTimeZoneRule first took effect. |
| [I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfirststartfromannualtimezonerule) | Obtains the time when the AnnualTimeZoneRule first took effect. |
| [I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfinalstartfromtimearraytimezonerule) | Obtains the time when the TimeArrayTimeZoneRule final took effect. |
| [I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getfinalstartfromannualtimezonerule) | Obtains the time when the AnnualTimeZoneRule final took effect. |
| [I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getnextstartfromtimearraytimezonerule) | Obtains the time when the TimeArrayTimeZoneRule next took effect. |
| [I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getnextstartfromannualtimezonerule) | Obtains the time when the AnnualTimeZoneRule next took effect. |
| [I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getprevstartfromtimearraytimezonerule) | Obtains the time when the TimeArrayTimeZoneRule previous took effect. |
| [I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule\* rule, TimeZoneRuleQuery\* query)](#oh_i18n_getprevstartfromannualtimezonerule) | Obtains the time when the AnnualTimeZoneRule previous took effect. |
| [I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule\* rule, int32_t index, double\* result)](#oh_i18n_getstarttimeat) | Obtain the effective start time of a specific rule in the TimeArrayTimeZoneRule. |
| [I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule\* rule, int32_t year, TimeZoneRuleQuery\* query)](#oh_i18n_getstartinyear) | Obtain the effective start time of a specific rule for target year in the AnnualTimeZoneRule. |
| [I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray \*array, int32_t \*count)](#oh_i18n_stringarray_getcount) | Gets the number of elements in a string array. |
| [I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray \*array, int32_t index, const char \*\*value)](#oh_i18n_stringarray_get) | Gets the element in a string array with the specified index. |
| [I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray \*array)](#oh_i18n_stringarray_destroy) | Destroys the string array handle and frees the array and all the strings in it. |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray \*timeZoneArray, int32_t \*count)](#oh_i18n_timezonearray_getcount) | Obtains the number of elements in the time zone object array. |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray \*timeZoneArray, int32_t index, const OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezonearray_get) | Gets the element of the specified index in an array of time zone objects. |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray \*timeZoneArray)](#oh_i18n_timezonearray_destroy) | Destroys the time zone object array handle and releases the array and all TimeZone objects in the array. |
| [I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char \*zoneID, OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_createtimezonefromid) | Creates the TimeZone object corresponding to the specified time zone ID. |
| [I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone \*timeZone)](#oh_i18n_timezone_destroytimezone) | Destroys the TimeZone object and frees up memory. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone \*timeZone, char \*\*zoneID)](#oh_i18n_timezone_getid) | Obtains the ID of a specified TimeZone object. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone \*timeZone, const char \*locale, bool isDST, char \*\*displayName)](#oh_i18n_timezone_getdisplayname) | Gets the display name of a specified TimeZone object in a specified language. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone \*timeZone, int32_t \*rawOffset)](#oh_i18n_timezone_getrawoffset) | Gets the original offset of the specified TimeZone object. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone \*timeZone, double date, int32_t \*offset)](#oh_i18n_timezone_getoffset) | Obtains the offset of a specified TimeZone object at a specified time. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray \*\*zoneIDArray)](#oh_i18n_timezone_getavailableids) | Obtains the list of time zone IDs supported by the system. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray \*\*cityIDArray)](#oh_i18n_timezone_getavailablezonecityids) | This interface is used to obtain the list of time zone city IDs supported by the system. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char \*cityID, const char \*locale, char \*\*displayName)](#oh_i18n_timezone_getcitydisplayname) | Obtains the display name of a city in a specified time zone in a specified language. |
| [I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char \*cityID, OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_createtimezonefromcity) | Create a TimeZone object corresponding to the city in the specified time zone. |
| [I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray \*\*timeZoneArray)](#oh_i18n_timezonearray_createtimezonearraybylocation) | Creates an array of time zone objects corresponding to the specified location. |
| [I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char\* zoneID)](#oh_i18n_timezone_setappdefaulttimezonebyid) | Sets the default time zone for the current application. |
| [I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone \*\*timeZone)](#oh_i18n_timezone_getappdefaulttimezone) | Obtains the default time zone object used by the application. |
| [I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone \*timeZone, OH_i18n_ZoneRules \*\*zoneRules)](#oh_i18n_zonerules_createzonerules) | Obtains the time zone conversion rule of a specified TimeZone object. |
| [I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules \*zoneRules)](#oh_i18n_zonerules_destroyzonerules) | Destroys the ZoneRules object and frees up memory. |
| [I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules \*zoneRules, double date, OH_i18n_ZoneOffsetTransition \*\*transition)](#oh_i18n_zonerules_createnexttransition) | Gets the next transformation object of the specified time zone rule. |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition\* transition, double\* milliseconds)](#oh_i18n_zoneoffsettransition_getmilliseconds) | Obtains the timestamp of the time zone conversion point. |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition \*transition)](#oh_i18n_zoneoffsettransition_destroytransition) | Destroys the ZoneOffsetTransition object and releases memory. |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition\* transition, int32_t\* offsetBefore)](#oh_i18n_zoneoffsettransition_getoffsetbefore) | Obtains the offset before time zone conversion. |
| [I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition\* transition, int32_t\* offsetAfter)](#oh_i18n_zoneoffsettransition_getoffsetafter) | Obtains the offset after time zone conversion. |

## Enum type description

### DateRuleType

```c
enum DateRuleType
```

**Description**

Enumerates the types of rules for defining dates.

<!--Device-enum DateRuleType--><!--Device-enum DateRuleType-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

| Enum item | Description |
| -- | -- |
| DOM = 0 | Indicates that day of the month. For example, October 16 in 2025 is the 16th day of October.<br><!--Device-DOM = 0--><!--Device-DOM = 0-End--> |
| DOW = 1 | Indicates that weekday of the month. For example, October 16 in 2025 is the third Thursday of October.<br><!--Device-DOW = 1--><!--Device-DOW = 1-End--> |
| DOW_GEQ_DOM = 2 | Indicates that first weekday after the specified day of the month. For example, October 16 in 2025 is the first Thursday after the 13th, 14th, or 15th day of October.<br><!--Device-DOW_GEQ_DOM = 2--><!--Device-DOW_GEQ_DOM = 2-End--> |
| DOW_LEQ_DOM = 3 | Indicates that last weekday before the specified day of the month. For example, October 16 in 2025 is the last Thursday before the 20th day of October.<br><!--Device-DOW_LEQ_DOM = 3--><!--Device-DOW_LEQ_DOM = 3-End--> |

### TimeRuleType

```c
enum TimeRuleType
```

**Description**

Enumerates the types of rules for defining time.

<!--Device-enum TimeRuleType--><!--Device-enum TimeRuleType-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

| Enum item | Description |
| -- | -- |
| WALL_TIME = 0 | Indicates that local clock time (not subject to time zone offset).<br><!--Device-WALL_TIME = 0--><!--Device-WALL_TIME = 0-End--> |
| STANDARD_TIME = 1 | Indicates that local standard time (not subject to DST offset).<br><!--Device-STANDARD_TIME = 1--><!--Device-STANDARD_TIME = 1-End--> |
| UTC_TIME = 2 | Indicates that world standard time (UTC time).<br><!--Device-UTC_TIME = 2--><!--Device-UTC_TIME = 2-End--> |


## Function description

### OH_i18n_GetTimeZoneRules()

```c
I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)
```

**Description**

Obtains the timezone rules by timezone ID.

<!--Device-I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)--><!--Device-I18n_ErrorCode OH_i18n_GetTimeZoneRules(const char* timeZoneID, TimeZoneRules* rules)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* timeZoneID | Indicates the timezone ID, such as **Asia/Shanghai**. |
| [TimeZoneRules](capi-i18n-timezonerules.md)\* rules | Indicates the TimeZoneRules[TimeZoneRules](capi-i18n-timezonerules.md) of timezoneID. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the TimeArrayTimeZoneRule first took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | Indicates the rule defined by TimeArrayTimeZoneRule[TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetFirstStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the AnnualTimeZoneRule first took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFirstStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | Indicates the rule defined by AnnualTimeZoneRule[AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the TimeArrayTimeZoneRule final took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | Indicates the rule defined by TimeArrayTimeZoneRule[TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetFinalStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the AnnualTimeZoneRule final took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetFinalStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | Indicates the rule defined by AnnualTimeZoneRule[AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetNextStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the TimeArrayTimeZoneRule next took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | Indicates the rule defined by TimeArrayTimeZoneRule[TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetNextStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the AnnualTimeZoneRule next took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetNextStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | Indicates the rule defined by AnnualTimeZoneRule[AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the TimeArrayTimeZoneRule previous took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromTimeArrayTimeZoneRule(TimeArrayTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | Indicates the rule defined by TimeArrayTimeZoneRule[TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetPrevStartFromAnnualTimeZoneRule()

```c
I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)
```

**Description**

Obtains the time when the AnnualTimeZoneRule previous took effect.

<!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetPrevStartFromAnnualTimeZoneRule(AnnualTimeZoneRule* rule, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | Indicates the rule defined by AnnualTimeZoneRule[AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md). |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and query result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetStartTimeAt()

```c
I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)
```

**Description**

Obtain the effective start time of a specific rule in the TimeArrayTimeZoneRule.

<!--Device-I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)--><!--Device-I18n_ErrorCode OH_i18n_GetStartTimeAt(TimeArrayTimeZoneRule* rule, int32_t index, double* result)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md)\* rule | Indicates the rule defined by TimeArrayTimeZoneRule[TimeArrayTimeZoneRule](capi-i18n-timearraytimezonerule.md). |
| int32_t index | Index of the start time. Value range: [0, rule.numStartTimes - 1]. |
| double\* result | Time when the rule takes effect, in milliseconds. The value is Unix timestamp. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_GetStartInYear()

```c
I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)
```

**Description**

Obtain the effective start time of a specific rule for target year in the AnnualTimeZoneRule.

<!--Device-I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)--><!--Device-I18n_ErrorCode OH_i18n_GetStartInYear(AnnualTimeZoneRule* rule, int32_t year, TimeZoneRuleQuery* query)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md)\* rule | Indicates the rule defined by AnnualTimeZoneRule[AnnualTimeZoneRule](capi-i18n-annualtimezonerule.md). |
| int32_t year | Indicates the year used to get the rule defined by AnnualTimeZoneRule. |
| [TimeZoneRuleQuery](capi-i18n-timezonerulequery.md)\* query | Indicates the query information and result. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | [SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. [ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Invalid parameter. Possible causes: Parameter verification failed. [UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as memory error. |

### OH_i18n_StringArray_GetCount()

```c
I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)
```

**Description**

Gets the number of elements in a string array.

<!--Device-I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_GetCount(const OH_i18n_StringArray *array, int32_t *count)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] Pointer to the string array handle. |
| int32_t \*count | [out] indicates the pointer to the number of elements. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_StringArray_Get()

```c
I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)
```

**Description**

Gets the element in a string array with the specified index.

<!--Device-I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_Get(const OH_i18n_StringArray *array, int32_t index, const char **value)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] Pointer to the string array handle. |
| int32_t index | [in] indicates the element index. Value range: [0, count - 1]. |
| const char \*\*value | [out] indicates a pointer to a character string. The string is held by an array handle and is a read-only reference; The caller cannot be free. The life cycle of the caller is the same as that of the array. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_StringArray_Destroy()

```c
I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)
```

**Description**

Destroys the string array handle and frees the array and all the strings in it.

<!--Device-I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)--><!--Device-I18n_ErrorCode OH_i18n_StringArray_Destroy(OH_i18n_StringArray *array)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*array | [in] indicates the handle of the string array to be destroyed. The handle is no longer valid after the function returns. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZoneArray_GetCount()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)
```

**Description**

Obtains the number of elements in the time zone object array.

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_GetCount(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t *count)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] Pointer to the handle of the time zone object array. |
| int32_t \*count | [out] indicates the pointer to the number of elements. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZoneArray_Get()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)
```

**Description**

Gets the element of the specified index in an array of time zone objects.

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Get(const OH_i18n_TimeZoneArray *timeZoneArray, int32_t index, const OH_i18n_TimeZone **timeZone)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] Pointer to the handle of the time zone object array. |
| int32_t index | [in] indicates the element index. Value range: [0, count - 1]. |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] indicates the pointer to the TimeZone object. This object is held by an array handle and is a read-only reference; The caller must not call [OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone) free, which has the same life cycle as array. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZoneArray_Destroy()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)
```

**Description**

Destroys the time zone object array handle and releases the array and all TimeZone objects in the array.

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_Destroy(OH_i18n_TimeZoneArray *timeZoneArray)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*timeZoneArray | [in] indicates the array handle of the time zone object to be destroyed. The handle is no longer valid after the function returns. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_CreateTimeZoneFromID()

```c
I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)
```

**Description**

Creates the TimeZone object corresponding to the specified time zone ID.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromID(const char *zoneID, OH_i18n_TimeZone **timeZone)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_TimeZone_DestroyTimeZone()](#oh_i18n_timezone_destroytimezone)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*zoneID | [in] indicates the time zone ID, for example, **Asia/Shanghai**. The value cannot be NULL. If the value is an empty string, the system time zone is used. |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] indicates the pointer to the created TimeZone object. Use [OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_DestroyTimeZone()

```c
I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)
```

**Description**

Destroys the TimeZone object and frees up memory.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_DestroyTimeZone(OH_i18n_TimeZone *timeZone)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object to be destroyed. After the function is returned, the pointer is no longer valid. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetID()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)
```

**Description**

Obtains the ID of a specified TimeZone object.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetID(const OH_i18n_TimeZone *timeZone, char **zoneID)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object. |
| char \*\*zoneID | [out] indicates the pointer to the obtained time zone ID. Memory is allocated by malloc(), free( *zoneID) is used to free the string, and *zoneID is set to NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as a memory error. </li> </ul> |

### OH_i18n_TimeZone_GetDisplayName()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)
```

**Description**

Gets the display name of a specified TimeZone object in a specified language.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetDisplayName(const OH_i18n_TimeZone *timeZone, const char *locale, bool isDST, char **displayName)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object. |
| const char \*locale | [in] indicates the system locale, which consists of the language, text, and country/region. If the value is blank, the current system locale is used. |
| bool isDST | [in] indicates whether to display the DST information. **true** indicates that the information is displayed, and **false** indicates that the information is not displayed. The default value is false. |
| char \*\*displayName | [out] indicates a pointer to the obtained display name. Memory is allocated by malloc(), free( *displayName) is used to free the string, and *displayName is set to NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as a memory error. </li> </ul> |

### OH_i18n_TimeZone_GetRawOffset()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)
```

**Description**

Gets the original offset of the specified TimeZone object.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetRawOffset(const OH_i18n_TimeZone *timeZone, int32_t *rawOffset)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object. |
| int32_t \*rawOffset | [out] indicates the pointer to the original offset of the obtained time zone, in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetOffset()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)
```

**Description**

Obtains the offset of a specified TimeZone object at a specified time.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetOffset(const OH_i18n_TimeZone *timeZone, double date, int32_t *offset)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object. |
| double date | [in] indicates the specified time, in milliseconds. The default value is the current system time. |
| int32_t \*offset | [out] indicates the pointer to the obtained time zone offset, in milliseconds. If the DST is used, the offset is the original offset plus the DST offset. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetAvailableIDs()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)
```

**Description**

Obtains the list of time zone IDs supported by the system.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableIDs(OH_i18n_StringArray **zoneIDArray)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_StringArray_Destroy()](#oh_i18n_stringarray_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*\*zoneIDArray | [out] indicates the pointer to the handle of the obtained string array. Use [OH_i18n_StringArray_Destroy()](capi-timezone-h.md#oh_i18n_stringarray_destroy) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetAvailableZoneCityIDs()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)
```

**Description**

This interface is used to obtain the list of time zone city IDs supported by the system.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAvailableZoneCityIDs(OH_i18n_StringArray **cityIDArray)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_StringArray_Destroy()](#oh_i18n_stringarray_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_StringArray](capi-i18n-oh-i18n-stringarray.md) \*\*cityIDArray | [out] indicates the pointer to the handle of the obtained string array. Use [OH_i18n_StringArray_Destroy()](capi-timezone-h.md#oh_i18n_stringarray_destroy) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetCityDisplayName()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)
```

**Description**

Obtains the display name of a city in a specified time zone in a specified language.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetCityDisplayName(const char *cityID, const char *locale, char **displayName)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*cityID | [in] indicates the city ID of the time zone. |
| const char \*locale | [in] indicates the system locale, which consists of the language, text, and country/region. |
| char \*\*displayName | [out] indicates the pointer to the display name of the obtained city. Memory is allocated by malloc(), free(*displayName) is used to free the string, and *displayName is set to NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as a memory error. </li> </ul> |

### OH_i18n_TimeZone_CreateTimeZoneFromCity()

```c
I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)
```

**Description**

Create a TimeZone object corresponding to the city in the specified time zone.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_CreateTimeZoneFromCity(const char *cityID, OH_i18n_TimeZone **timeZone)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_TimeZone_DestroyTimeZone()](#oh_i18n_timezone_destroytimezone)

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*cityID | [in] indicates the city ID of the time zone. The value must be the city ID of the time zone supported by the system. |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] indicates the pointer to the created TimeZone object. Use [OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation()

```c
I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)
```

**Description**

Creates an array of time zone objects corresponding to the specified location.

<!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)--><!--Device-I18n_ErrorCode OH_i18n_TimeZoneArray_CreateTimeZoneArrayByLocation(double longitude, double latitude, OH_i18n_TimeZoneArray **timeZoneArray)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_TimeZoneArray_Destroy()](#oh_i18n_timezonearray_destroy)

**Parameters**:

| Parameter | Description |
| -- | -- |
| double longitude | [in] indicates the longitude. The value range is[-180, 179.9). A positive value indicates east longitude and a negative value indicates west longitude. |
| double latitude | [in] indicates the latitude. The value range is[-90, 89.9). Positive values indicate north latitude and negative values indicate south latitude. |
| [OH_i18n_TimeZoneArray](capi-i18n-oh-i18n-timezonearray.md) \*\*timeZoneArray | [out] indicates the pointer to the array handle of the obtained time zone object. If no time zone is matched, an empty array is returned(the number of elements is 0). NULL is not returned. Use [OH_i18n_TimeZoneArray_Destroy()](capi-timezone-h.md#oh_i18n_timezonearray_destroy) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_SetAppDefaultTimeZoneById()

```c
I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)
```

**Description**

Sets the default time zone for the current application.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_SetAppDefaultTimeZoneById(const char* zoneID)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* zoneID | [in] indicates the time zone ID to be set for the application, for example, **Asia/Shanghai**. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_TimeZone_GetAppDefaultTimeZone()

```c
I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)
```

**Description**

Obtains the default time zone object used by the application.

<!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)--><!--Device-I18n_ErrorCode OH_i18n_TimeZone_GetAppDefaultTimeZone(OH_i18n_TimeZone **timeZone)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*\*timeZone | [out] indicates the pointer to the TimeZone object. The object is a read-only reference managed by the system internally. It must not be freed by calling [OH_i18n_TimeZone_DestroyTimeZone()](capi-timezone-h.md#oh_i18n_timezone_destroytimezone), nor free. If the default time zone has been set by calling [OH_i18n_TimeZone_SetAppDefaultTimeZoneById()](capi-timezone-h.md#oh_i18n_timezone_setappdefaulttimezonebyid), the set time zone object is returned. Otherwise, the system time zone object is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as a memory error. </li> </ul> |

### OH_i18n_ZoneRules_CreateZoneRules()

```c
I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)
```

**Description**

Obtains the time zone conversion rule of a specified TimeZone object.

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateZoneRules(const OH_i18n_TimeZone *timeZone, OH_i18n_ZoneRules **zoneRules)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_ZoneRules_DestroyZoneRules()](#oh_i18n_zonerules_destroyzonerules)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_TimeZone](capi-i18n-oh-i18n-timezone.md) \*timeZone | [in] Pointer to the TimeZone object. |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*\*zoneRules | [out] indicates the pointer to the obtained time zone conversion rule. Use [OH_i18n_ZoneRules_DestroyZoneRules()](capi-timezone-h.md#oh_i18n_zonerules_destroyzonerules) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_ZoneRules_DestroyZoneRules()

```c
I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)
```

**Description**

Destroys the ZoneRules object and frees up memory.

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_DestroyZoneRules(OH_i18n_ZoneRules *zoneRules)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*zoneRules | [in] Pointer to the ZoneRules object to be destroyed. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_ZoneRules_CreateNextTransition()

```c
I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)
```

**Description**

Gets the next transformation object of the specified time zone rule.

<!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)--><!--Device-I18n_ErrorCode OH_i18n_ZoneRules_CreateNextTransition(const OH_i18n_ZoneRules *zoneRules, double date, OH_i18n_ZoneOffsetTransition **transition)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Resource release**: [OH_i18n_ZoneOffsetTransition_DestroyTransition()](#oh_i18n_zoneoffsettransition_destroytransition)

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_ZoneRules](capi-i18n-oh-i18n-zonerules.md) \*zoneRules | [in] Pointer to the ZoneRules object. |
| double date | [in] indicates the timestamp of the next conversion, in milliseconds. The default value is the current system time. |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) \*\*transition | [out] indicates the pointer to the obtained ZoneOffsetTransition object. If no conversion exists, the value is NULL. Use [OH_i18n_ZoneOffsetTransition_DestroyTransition()](capi-timezone-h.md#oh_i18n_zoneoffsettransition_destroytransition) to release. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> <li>[UNEXPECTED_ERROR](capi-errorcode-h.md#i18n_errorcode) 8900050 - Unexpected error, such as a memory error. </li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetMilliseconds()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)
```

**Description**

Obtains the timestamp of the time zone conversion point.

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetMilliseconds(const OH_i18n_ZoneOffsetTransition* transition, double* milliseconds)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] Pointer to the ZoneOffsetTransition object. |
| double\* milliseconds | [out] indicates the pointer to the timestamp of the obtained conversion point, in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_ZoneOffsetTransition_DestroyTransition()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)
```

**Description**

Destroys the ZoneOffsetTransition object and releases memory.

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_DestroyTransition(OH_i18n_ZoneOffsetTransition *transition)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md) \*transition | [in] Pointer to the ZoneOffsetTransition object to be destroyed. After the function is returned, the pointer is no longer valid. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetOffsetBefore()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)
```

**Description**

Obtains the offset before time zone conversion.

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetBefore(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetBefore)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] Pointer to the ZoneOffsetTransition object. |
| int32_t\* offsetBefore | [out] indicates the pointer to the obtained offset before conversion, in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |

### OH_i18n_ZoneOffsetTransition_GetOffsetAfter()

```c
I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)
```

**Description**

Obtains the offset after time zone conversion.

<!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)--><!--Device-I18n_ErrorCode OH_i18n_ZoneOffsetTransition_GetOffsetAfter(const OH_i18n_ZoneOffsetTransition* transition, int32_t* offsetAfter)-End-->

**System capability**: SystemCapability.Global.I18n

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_i18n_ZoneOffsetTransition](capi-i18n-oh-i18n-zoneoffsettransition.md)\* transition | [in] Pointer to the ZoneOffsetTransition object. |
| int32_t\* offsetAfter | [out] indicates the pointer to the obtained converted offset, in milliseconds. |

**Returns**:

| Type | Description |
| -- | -- |
| [I18n_ErrorCode](capi-errorcode-h.md#i18n_errorcode) | Return the execution result. <ul> <li>[SUCCESS](capi-errorcode-h.md#i18n_errorcode) 0 - Success. </li> <li>[ERROR_INVALID_PARAMETER](capi-errorcode-h.md#i18n_errorcode) 8900001 - Parameter verification failed. </li> </ul> |


