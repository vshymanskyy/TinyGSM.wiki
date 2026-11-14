<!--
---
title: "TinyGsmTime"
description: "The CRTP parent class for time printing and retrieval functions."
id: "class_tiny_gsm_time"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmTime.tpp"
source_line: 45
generated_at: "2026-11-13"
---
-->

# TinyGsmTime (class)

**Module:** **[TinyGsmTime](class_tiny_gsm_time.html)**
The CRTP parent class for time printing and retrieval functions.

`#include <src/mixins/TinyGsmTime.tpp>`

## Time functions

| | Name |
| --- | --- |
| String | **[getGSMDateTime](#adaaa4aba622ee5d874fcc2abc6109e84)**([TinyGSMDateTimeFormat](_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714) format)<br>Get the Date Time as a String. |
| bool | **[getNetworkTime](#a68d9baf6ba1f006441b3d71e5e058cdb)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second, float \* timezone)<br>Get the date and time as parts. |
| bool | **[getNetworkUTCTime](#ae8e03f2f8c124b8758383ac8c109bc9e)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second, float \* timezone)<br>Get the date and time as parts in UTC. |
| uint32_t | **[getNetworkEpoch](#a96cf8b52cd88938c4211d17de826376e)**([TinyGSM_EpochStart](_tiny_gsm_time_8tpp.md#a5addcc95a1822928505c18c8b9b9a277) epoch = <a href="_tiny_gsm_time_8tpp.html#a5addcc95a1822928505c18c8b9b9a277a15395d0642f86c5992abbca5e56e2b29" class="m-doc">TinyGSM_EpochStart::<wbr />UNIX</a>)<br>Get the Date/Time as an epoch value. |

## Public Functions Documentation

### Time functions

#### function getGSMDateTime(TinyGSMDateTimeFormat)

<a id="adaaa4aba622ee5d874fcc2abc6109e84"></a>&#8203;

```cpp
String getGSMDateTime(TinyGSMDateTimeFormat format)
```

- **Parameters**:
  - **format** The date or time part to get: [TinyGSMDateTimeFormat::DATE_FULL](_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714a3a71049a0bde1d65e19880990e6a9b75), [TinyGSMDateTimeFormat::DATE_TIME](_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714a43354b9116100a9ffc05d385bd6eb65a), or [TinyGSMDateTimeFormat::DATE_DATE](_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714ab7b6a20afa4e115d7973ed731f60aa36)
- **Return**: The date and/or time from the module

#### function getNetworkTime(int \*, int \*, int \*, int \*, int \*, int \*, float \*)

<a id="a68d9baf6ba1f006441b3d71e5e058cdb"></a>&#8203;

```cpp
bool getNetworkTime(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone)
```

> [!IMPORTANT]
> This function does only coarse validation of the returned values. A true return guarantees that the response from the modem was parseable and the values are within a reasonable range. A true response does not guarantee that the values are strictly correct and don't represent an impossible or invalid date/time.

<!-- end alert -->

> [!NOTE]
> getNetworkTime and getNetworkUTCTime both require a float which they will fill with a timezone in **decimal hours**. `NTPServerSync` and `setTimeZone`, however, require an integer timezone in **quarter hours** as input..

<!-- end alert -->

- **Parameters**:
  - **year** Pointer to an int for the year
  - **month** Pointer to an int for the month
  - **day** Pointer to an int for the day
  - **hour** Pointer to an int for the hour
  - **minute** Pointer to an int for the minute
  - **second** Pointer to an int for the second
  - **timezone** Pointer to a float for the timezone in **decimal hours**.
- **Return**: True if the references have been filled with roughly validated values from the GSM module, false otherwise.

#### function getNetworkUTCTime(int \*, int \*, int \*, int \*, int \*, int \*, float \*)

<a id="ae8e03f2f8c124b8758383ac8c109bc9e"></a>&#8203;

```cpp
bool getNetworkUTCTime(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone)
```

> [!IMPORTANT]
> This function does only coarse validation of the returned values. A true return guarantees that the response from the modem was parseable and the values are within a reasonable range. A true response does not guarantee that the values are strictly correct and don't represent an impossible or invalid date/time.

<!-- end alert -->

> [!NOTE]
> getNetworkTime and getNetworkUTCTime both require a float which they will fill with a timezone in **decimal hours**. `NTPServerSync` and `setTimeZone`, however, require an integer timezone in **quarter hours** as input..

<!-- end alert -->

- **Parameters**:
  - **year** Pointer to an int for the year
  - **month** Pointer to an int for the month
  - **day** Pointer to an int for the day
  - **hour** Pointer to an int for the hour
  - **minute** Pointer to an int for the minute
  - **second** Pointer to an int for the second
  - **timezone** Pointer to a float for the timezone in **decimal hours**.
- **Return**: True if the references have been filled with roughly validated values from the GSM module, false otherwise.

#### function getNetworkEpoch(TinyGSM_EpochStart)

<a id="a96cf8b52cd88938c4211d17de826376e"></a>&#8203;

```cpp
uint32_t getNetworkEpoch(TinyGSM_EpochStart epoch = <a href="_tiny_gsm_time_8tpp.html#a5addcc95a1822928505c18c8b9b9a277a15395d0642f86c5992abbca5e56e2b29" class="m-doc">TinyGSM_EpochStart::<wbr />UNIX</a>)
```

- **Parameters**:
  - **epoch** The epoch start to use.
- **Return**: The offset from the start of the epoch or 0 if the epoch could not be retrieved.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
