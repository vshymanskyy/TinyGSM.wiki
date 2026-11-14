<!--
---
title: "TinyGsmCellularData"
description: "The CRTP parent class for SIM card, cellular network and cellular data functions."
id: "class_tiny_gsm_cellular_data"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmCellularData.tpp"
source_line: 50
generated_at: "2026-11-13"
---
-->

# TinyGsmCellularData (class)

**Module:** **[TinyGsmCellularData](class_tiny_gsm_cellular_data.html)**
The CRTP parent class for SIM card, cellular network and cellular data functions.

`#include <src/mixins/TinyGsmCellularData.tpp>`

## SIM card functions

| | Name |
| --- | --- |
| bool | **[simUnlock](#a46b40b70163ca37dd1883f6e1bec7272)**(const char \* pin)<br>Unlock the SIM card with a PIN code. |
| String | **[getSimCCID](#a2394167c2b2c642ace167c119c3deeb4)**()<br>Get the SIM card's CCID via AT+CCID. |
| String | **[getIMEI](#a3f0b243a229a2aff6734338079d2e4e0)**()<br>Get the modem's TA Serial Number Identification (IMEI) via AT+GSN. |
| String | **[getIMSI](#a347b32fc42b5e83a9de8c1aed89f2b8f)**()<br>Get the modem's International Mobile Subscriber Identity (IMSI) via AT+CIMI. |
| [SimStatus](_tiny_gsm_cellular_data_8tpp.md#a88faf9e645594ddb7300d159bc0fe5e0) | **[getSimStatus](#aa8dce718093a53a8be05dd75958f721b)**(uint32_t timeout_ms = 10000L)<br>Get the SIM card status. |

## Cellular data functions

> [!TIP]
> These functions are labeled `GPRS` for historical reasons - when the library was first developed, GPRS was the primary cellular data technology.

<!-- end alert -->
| | Name |
| --- | --- |
| bool | **[dataConnect](#a3f5c815c342ec843815275714f49ea38)**(const char \* apn, const char \* user = nullptr, const char \* pwd = nullptr)<br>Connect to a cellular data network. |
| bool | **[dataDisconnect](#a9cd2d7200cca08f6c77c5d0d7ad23297)**()<br>Disconnect from the cellular data network. |
| bool | **[isDataConnected](#a1986a60dd0359e7f7fcc00714bb7b596)**()<br>Check if currently attached to the cellular data network. |
| bool | **[gprsConnect](#a5e70cb2c0089d90785b4fbacad7d9cc6)**(const char \* apn, const char \* user = nullptr, const char \* pwd = nullptr)<br>Connect to a cellular data network. |
| bool | **[gprsDisconnect](#a9d9449ead109f7cd29c1f1a51b05262c)**()<br>Disconnect from the cellular data network. |
| bool | **[isGprsConnected](#a5320772696eee50a92607c08aeffe4f5)**()<br>Check if currently attached to the cellular data network. |
| String | **[getOperator](#a9f2024e87d6ee10f9ba63ba2d3803d83)**()<br>Get the current network operator. |
| String | **[getProvider](#a24b68e67990b72c3f27e2878ef4c6c36)**()<br>Get the current network provider. |

## Public Functions Documentation

### SIM card functions

#### function simUnlock(const char \*)

<a id="a46b40b70163ca37dd1883f6e1bec7272"></a>&#8203;

```cpp
bool simUnlock(const char * pin)
```

- **Parameters**:
  - **pin** The PIN code to unlock the SIM card.
- **Return**: True if the SIM card was successfully unlocked, false otherwise

#### function getSimCCID()

<a id="a2394167c2b2c642ace167c119c3deeb4"></a>&#8203;

```cpp
String getSimCCID()
```

- **Return**: The SIM card&#x27;s CCID as a String.

#### function getIMEI()

<a id="a3f0b243a229a2aff6734338079d2e4e0"></a>&#8203;

```cpp
String getIMEI()
```

- **Return**: The modem&#x27;s IMEI as a String.

#### function getIMSI()

<a id="a347b32fc42b5e83a9de8c1aed89f2b8f"></a>&#8203;

```cpp
String getIMSI()
```

- **Return**: The modem&#x27;s IMSI as a String.

#### function getSimStatus(uint32_t)

<a id="aa8dce718093a53a8be05dd75958f721b"></a>&#8203;

```cpp
SimStatus getSimStatus(uint32_t timeout_ms = 10000L)
```

- **Parameters**:
  - **timeout_ms** The timeout in milliseconds to wait for a response.
- **Return**: The SIM card status as a <a href="_tiny_gsm_cellular_data_8tpp.html#a88faf9e645594ddb7300d159bc0fe5e0" class="m-doc">SimStatus</a> enum value.

### Cellular data functions

> [!TIP]
> These functions are labeled `GPRS` for historical reasons - when the library was first developed, GPRS was the primary cellular data technology.

<!-- end alert -->

#### function dataConnect(const char \*, const char \*, const char \*)

<a id="a3f5c815c342ec843815275714f49ea38"></a>&#8203;

```cpp
bool dataConnect(const char * apn, const char * user = nullptr, const char * pwd = nullptr)
```

- **Parameters**:
  - **apn** The Access Point Name (APN) for the network.
  - **user** The username for the APN (optional).
  - **pwd** The password for the APN (optional).
- **Return**: True if the connection was successful, false otherwise.

#### function dataDisconnect()

<a id="a9cd2d7200cca08f6c77c5d0d7ad23297"></a>&#8203;

```cpp
bool dataDisconnect()
```

- **Return**: True if the disconnection was successful, false otherwise.

#### function isDataConnected()

<a id="a1986a60dd0359e7f7fcc00714bb7b596"></a>&#8203;

```cpp
bool isDataConnected()
```

- **Return**: True if connected, false otherwise.

#### function gprsConnect(const char \*, const char \*, const char \*)

<a id="a5e70cb2c0089d90785b4fbacad7d9cc6"></a>&#8203;

```cpp
bool gprsConnect(const char * apn, const char * user = nullptr, const char * pwd = nullptr)
```

- **Parameters**:
  - **apn** The Access Point Name (APN) for the network.
  - **user** The username for the APN (optional).
  - **pwd** The password for the APN (optional).
- **Return**: True if the connection was successful, false otherwise.    This is an overload for historical reasons. Use <code><a href="class_tiny_gsm_cellular_data.html#a3f5c815c342ec843815275714f49ea38" class="m-doc">dataConnect()</a></code> instead.

#### function gprsDisconnect()

<a id="a9d9449ead109f7cd29c1f1a51b05262c"></a>&#8203;

```cpp
bool gprsDisconnect()
```

- **Return**: True if the disconnection was successful, false otherwise.    This is an overload for historical reasons. Use <code><a href="class_tiny_gsm_cellular_data.html#a9cd2d7200cca08f6c77c5d0d7ad23297" class="m-doc">dataDisconnect()</a></code> instead.

#### function isGprsConnected()

<a id="a5320772696eee50a92607c08aeffe4f5"></a>&#8203;

```cpp
bool isGprsConnected()
```

- **Return**: True if connected, false otherwise.    This is an overload for historical reasons. Use <code><a href="class_tiny_gsm_cellular_data.html#a1986a60dd0359e7f7fcc00714bb7b596" class="m-doc">isDataConnected()</a></code> instead.

#### function getOperator()

<a id="a9f2024e87d6ee10f9ba63ba2d3803d83"></a>&#8203;

```cpp
String getOperator()
```

- **Return**: The current network operator as a String.

#### function getProvider()

<a id="a24b68e67990b72c3f27e2878ef4c6c36"></a>&#8203;

```cpp
String getProvider()
```

- **Return**: The current network provider as a String.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
