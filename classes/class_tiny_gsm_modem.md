---
title: "TinyGsmModem"
description: "The CRTP parent class for basic modem functions."
id: "class_tiny_gsm_modem"
kind: "class"
project: "TinyGSM"
version: "0.12.0"
source_file: "src/TinyGsmModem.tpp"
source_line: 102
generated_at: "2026-10-26"
---

# TinyGsmModem (class)

**Module:** **[TinyGsmModem](class_tiny_gsm_modem.html)**
The CRTP parent class for basic modem functions.

`#include <src/TinyGsmModem.tpp>`

## Basic functions

| | Name |
| --- | --- |
| bool | **[begin](#ae4397a65939a770e478e29c718d13e59)**(const char \* pin = nullptr)<br>Sets up the GSM module. |
| bool | **[init](#a27f7f71fb1a2008dc57f6d454564022c)**(const char \* pin = nullptr)<br>Sets up the GSM module. |
| template <typename... Args><br>void | **[sendAT](#afa190e606feb7831c86094577064d2e6)**(Args... cmd)<br>Recursive variadic template to send AT commands. |
| bool | **[setBaud](#a279bffb4e905f1150dadab726e8482f2)**(uint32_t baud)<br>Set the module baud rate. |
| bool | **[setDefaultBaud](#ac0a4b1d359f20a7bf54667858141b591)**(uint32_t baud)<br>Set the default baud rate for the modem, ie, the baud rate that the modem will use after a reset or power cycle. |
| template <class StreamObject><br>bool | **[forceModemBaud](#a0ff68001b77fed375db7e048bc5ab5f4)**(StreamObject & at_serial, uint32_t targetBaud)<br>Attempt to set the modem baud rate by trying set the command to change the baud rate to various common baud rates and seeing if the modem responds to AT commands at that baud rate. |
| bool | **[testAT](#a5bfedec6b19edfbcbc0a5832fff7d603)**(uint32_t timeout_ms = 10000L)<br>Test response to AT commands. |
| int8_t | **[waitResponse](#a4416426fc61492fcb761139b85f1535b)**(uint32_t timeout_ms, String & data, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = ModemConfig::GSM_OK, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = ModemConfig::GSM_ERROR, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr)<br>Listen for responses to commands and handle URCs. |
| int8_t | **[waitResponse](#a5d04ca30762417cd04f0df3b620b6df7)**(uint32_t timeout_ms, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = ModemConfig::GSM_OK, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = ModemConfig::GSM_ERROR, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr)<br>Listen for responses to commands and handle URCs. |
| int8_t | **[waitResponse](#ac8849ac15a91800244750682561c3938)**([GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = ModemConfig::GSM_OK, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = ModemConfig::GSM_ERROR, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr)<br>Listen for responses to commands and handle URCs; listening for 1 second. |
| String | **[getConfiguredModem](#a2f9a76aa8ef51867e560196a8261c170)**()<br>Gets the configured modem manufacture and model based on the compile-time traits. |
| String | **[getModemInfo](#a587c942eefa8b4905da4cfaf79d04c53)**()<br>Asks for modem information via the 3GPP TS 27.007 standard ATI command. |
| String | **[getModemName](#a500246b8d736f654ffd91db17664e42a)**()<br>Get the modem name - a combination of the manufacturer and model, as the modem calls itself. |
| String | **[getModemManufacturer](#a3bf0eb3d18cefc70a0277103719873aa)**()<br>Get the modem manufacturer. |
| String | **[getModemModel](#ae0ca787c0bb16776f3b326a899c39d4e)**()<br>Get the modem model. |
| String | **[getModemRevision](#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)**()<br>Get the modem revision information. |
| String | **[getModemSerialNumber](#a3a13f308ec6beb7e2a270d1ece67978e)**()<br>Get the modem serial number. |
| bool | **[factoryDefault](#a229a18e6a1226a51301ba3a41f75947d)**()<br>Reset the module to factory defaults. |

## Power functions

| | Name |
| --- | --- |
| bool | **[restart](#a986567555e19bc82fc3f4f154f89de40)**(const char \* pin = nullptr)<br>Restart the module. |
| bool | **[poweroff](#ab46d127fe8c4352aa21925e429c799d0)**()<br>Power off the module. |
| bool | **[powerOff](#ac6d0ce36377992e00b0d38c5cb1a9126)**()<br>Power off the module. |
| bool | **[radioOff](#a084efec47f33f71933c2084bf4c3fead)**()<br>Turn off the module radio. |
| bool | **[sleepEnable](#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)**(bool enable = true)<br>Enable sleep on the module. |
| bool | **[setPhoneFunctionality](#a496f2e6fb026bea432f2f3d31b50d2be)**(uint8_t fun, bool reset = false)<br>Set the phone functionality. |

## Generic network functions

| | Name |
| --- | --- |
| regStatusType | **[getRegistrationStatus](#a75286fdda3bb1672f1c88a06d010c04d)**()<br>Get the modem registration status on the network. |
| bool | **[isNetworkConnected](#ac6923f6667d67ec47e88a15d34d365fe)**()<br>Confirm whether the module is currently connected to the cellular data (GSM/GPRS/eGPRS/EPS/LTE, etc) network. |
| bool | **[waitForNetwork](#a8cdad3a71c520124dd1d5aed16ee726b)**(uint32_t timeout_ms = 60000L, bool check_signal = false)<br>Wait until the module has connected to the network. |
| int16_t | **[getSignalQuality](#a714c21a155a823bb32a7be87fde815bd)**()<br>Get the signal quality report. |
| String | **[getLocalIP](#a69cbe284005cf8831b0155f5ba721d87)**()<br>Get the Local IP address assigned to the module by the network as a String. |
| IPAddress | **[localIP](#ab6aae9d6513ea9496f79704367eeff44)**()<br>Get the Local IP address assigned to the module by the network as an IPAddress object. |

## Utilities

| | Name |
| --- | --- |
| template <typename T><br>void | **[streamPrint](#a03866a35c711956553c8acf7fd84aed4)**(T last)<br>Write a value to the modem stream. |
| template <typename T, typename... Args><br>void | **[streamPrint](#a571ab0adb68e9ccf086d93d13f8fa9f3)**(T head, Args... tail)<br>Recursively write multiple values to the modem stream. |
| void | **[streamWrite](#a2c3e4abbc6c1b8550bb216bc05dbc1e5)**(const char \* data, uint16_t len)<br>Write length-delimited data from RAM to the modem stream. |
| void | **[streamClear](#a7879aad8a0f9def7cd8d7450800b2d64)**()<br>Clear the modem stream attempting to parse any URC's in it. |
| void | **[streamDump](#a20ccc061bab4e038a8800c244e761ecd)**(int16_t expected_len)<br>Dump the modem stream, completely discarding any data in it without attempting to parse any URC's in it. |

## Public Functions Documentation

### Basic functions

#### function begin(const char \*)

<a id="ae4397a65939a770e478e29c718d13e59"></a>&#8203;

```cpp
bool begin(const char * pin = nullptr)
```

- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### function init(const char \*)

<a id="a27f7f71fb1a2008dc57f6d454564022c"></a>&#8203;

```cpp
bool init(const char * pin = nullptr)
```

- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### function sendAT(Args...)

<a id="afa190e606feb7831c86094577064d2e6"></a>&#8203;

```cpp
template <typename... Args>
void sendAT(Args... cmd)
```

- **Parameters**:
  - **cmd** The commands to send
- **Template Parameters**:
  - **Args**

#### function setBaud(uint32_t)

<a id="a279bffb4e905f1150dadab726e8482f2"></a>&#8203;

```cpp
bool setBaud(uint32_t baud)
```

> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and begin() the serial object.

<!-- end alert -->

- **Parameters**:
  - **baud** The baud rate to use
- **Return**: True if the baud rate was set successfully, false otherwise.

#### function setDefaultBaud(uint32_t)

<a id="ac0a4b1d359f20a7bf54667858141b591"></a>&#8203;

```cpp
bool setDefaultBaud(uint32_t baud)
```

- **Parameters**:
  - **baud** The baud rate to set the modem to use after a reset or power cycle.
- **Return**: True if the command was successful, false otherwise.

#### function forceModemBaud(StreamObject &, uint32_t)

<a id="a0ff68001b77fed375db7e048bc5ab5f4"></a>&#8203;

```cpp
template <class StreamObject>
bool forceModemBaud(StreamObject & at_serial, uint32_t targetBaud)
```

Unlike TinyGsmAutoBaud, this function will try to set the baud rate on the modem and will attempt to communicate with the modem at the new baud rate whether or not it gets a response at the old baud rate. This is useful in cases where the modem is set to a baud rate that is just a little too fast for the processor, where you might get a response but it will be garbled and not recognized as a response, because in this case you still want to try to set the baud rate.

> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and [begin()](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59) the serial object.

<!-- end alert -->

- **Parameters**:
  - **at_serial** The serial object to use for communicating with the modem
  - **targetBaud** The final baud rate to try to set the modem to
- **Template Parameters**:
  - **StreamObject**
- **Return**: True if the modem responded after the baud rate was set, false otherwise.

#### function testAT(uint32_t)

<a id="a5bfedec6b19edfbcbc0a5832fff7d603"></a>&#8203;

```cpp
bool testAT(uint32_t timeout_ms = 10000L)
```

- **Parameters**:
  - **timeout_ms** the amount of time to test for; optional with a default value of 10s.
- **Return**: True if the module responded to AT commands, false otherwise.

#### function waitResponse(uint32_t, String &, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr)

<a id="a4416426fc61492fcb761139b85f1535b"></a>&#8203;

```cpp
int8_t waitResponse(uint32_t timeout_ms, String & data, GsmConstStr r1 = ModemConfig::GSM_OK, GsmConstStr r2 = ModemConfig::GSM_ERROR, GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)
```

- **Parameters**:
  - **timeout_ms** The time to wait for a response. If a response is in progress when this expires, a bounded inter-character grace period allows the current response to finish.
  - **data** A string of data to fill in with response results
  - **r1** The first output to test against, optional with a default value of "OK"
  - **r2** The second output to test against, optional with a default value of "ERROR"
  - **r3** The third output to test against, optional with a default value of nullptr
  - **r4** The fourth output to test against, optional with a default value of nullptr
  - **r5** The fifth output to test against, optional with a default value of nullptr
  - **r6** The sixth output to test against, optional with a default value of nullptr
  - **r7** The seventh output to test against, optional with a default value of nullptr
  - **r8** The eighth output to test against, optional with a default value of nullptr
- **Return**: the index of the response input

#### function waitResponse(uint32_t, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr)

<a id="a5d04ca30762417cd04f0df3b620b6df7"></a>&#8203;

```cpp
int8_t waitResponse(uint32_t timeout_ms, GsmConstStr r1 = ModemConfig::GSM_OK, GsmConstStr r2 = ModemConfig::GSM_ERROR, GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)
```

- **Parameters**:
  - **timeout_ms** The time to wait for a response. If a response is in progress when this expires, a bounded inter-character grace period allows the current response to finish.
  - **r1** The first output to test against, optional with a default value of "OK"
  - **r2** The second output to test against, optional with a default value of "ERROR"
  - **r3** The third output to test against, optional with a default value of nullptr
  - **r4** The fourth output to test against, optional with a default value of nullptr
  - **r5** The fifth output to test against, optional with a default value of nullptr
  - **r6** The sixth output to test against, optional with a default value of nullptr
  - **r7** The seventh output to test against, optional with a default value of nullptr
  - **r8** The eighth output to test against, optional with a default value of nullptr
- **Return**: the index of the response input

#### function waitResponse(GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr, GsmConstStr)

<a id="ac8849ac15a91800244750682561c3938"></a>&#8203;

```cpp
int8_t waitResponse(GsmConstStr r1 = ModemConfig::GSM_OK, GsmConstStr r2 = ModemConfig::GSM_ERROR, GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)
```

- **Parameters**:
  - **r1** The first output to test against, optional with a default value of "OK"
  - **r2** The second output to test against, optional with a default value of "ERROR"
  - **r3** The third output to test against, optional with a default value of nullptr
  - **r4** The fourth output to test against, optional with a default value of nullptr
  - **r5** The fifth output to test against, optional with a default value of nullptr
  - **r6** The sixth output to test against, optional with a default value of nullptr
  - **r7** The seventh output to test against, optional with a default value of nullptr
  - **r8** The eighth output to test against, optional with a default value of nullptr
- **Return**: the index of the response input

#### function getConfiguredModem()

<a id="a2f9a76aa8ef51867e560196a8261c170"></a>&#8203;

```cpp
String getConfiguredModem()
```

> [!TIP]
> This does **not** query the modem for its actual manufacture and model, but rather returns the values that were set at compile time.

<!-- end alert -->

- **Return**: The configured modem manufacture and model based on the compile-time traits.

#### function getModemInfo()

<a id="a587c942eefa8b4905da4cfaf79d04c53"></a>&#8203;

```cpp
String getModemInfo()
```

> [!NOTE]
> The actual value and style of the response is quite varied

<!-- end alert -->

- **Return**: Some info about the GSM module.

#### function getModemName()

<a id="a500246b8d736f654ffd91db17664e42a"></a>&#8203;

```cpp
String getModemName()
```

- **Return**: The modem name

#### function getModemManufacturer()

<a id="a3bf0eb3d18cefc70a0277103719873aa"></a>&#8203;

```cpp
String getModemManufacturer()
```

- **Return**: The modem manufacturer

#### function getModemModel()

<a id="ae0ca787c0bb16776f3b326a899c39d4e"></a>&#8203;

```cpp
String getModemModel()
```

- **Return**: The modem model, as it calls itself

#### function getModemRevision()

<a id="a748dce8b32f1a5d4ca0f9bf9a5ea55a2"></a>&#8203;

```cpp
String getModemRevision()
```

What is returned as the revision may be either a hardware or a firmware version or some combination of both.

- **Return**: The modem revision information

#### function getModemSerialNumber()

<a id="a3a13f308ec6beb7e2a270d1ece67978e"></a>&#8203;

```cpp
String getModemSerialNumber()
```

This is usually equivalent to the IMEI for cellular modems and the MAC address for WiFi modems.

- **Return**: The modem serial number

#### function factoryDefault()

<a id="a229a18e6a1226a51301ba3a41f75947d"></a>&#8203;

```cpp
bool factoryDefault()
```

This generally restarts the module as well.

- **Return**: True if the module successfully reset to default, false otherwise.

### Power functions

#### function restart(const char \*)

<a id="a986567555e19bc82fc3f4f154f89de40"></a>&#8203;

```cpp
bool restart(const char * pin = nullptr)
```

- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was successfully restarted, false otherwise.

#### function poweroff()

<a id="ab46d127fe8c4352aa21925e429c799d0"></a>&#8203;

```cpp
bool poweroff()
```

**Deprecated**: [deprecated](deprecated.html#_deprecated000001)

- **Deprecated**:
deprecated
- **Return**: True if the module was successfully powered down, false otherwise.

#### function powerOff()

<a id="ac6d0ce36377992e00b0d38c5cb1a9126"></a>&#8203;

```cpp
bool powerOff()
```

- **Return**: True if the module was successfully powered down, false otherwise.

#### function radioOff()

<a id="a084efec47f33f71933c2084bf4c3fead"></a>&#8203;

```cpp
bool radioOff()
```

- **Return**: True if the module radio was successfully turned off, false otherwise.

#### function sleepEnable(bool)

<a id="ae293a3c9ef0c55ce7dbc05a29dd5c3a7"></a>&#8203;

```cpp
bool sleepEnable(bool enable = true)
```

For some modules this immediately puts the module to sleep, for others this sets them to be able to sleep based on pin levels.

- **Parameters**:
  - **enable** True to enable sleep, false to disable
- **Return**: True if sleep was successfully enabled or disabled, false otherwise.

#### function setPhoneFunctionality(uint8_t, bool)

<a id="a496f2e6fb026bea432f2f3d31b50d2be"></a>&#8203;

```cpp
bool setPhoneFunctionality(uint8_t fun, bool reset = false)
```

- **Parameters**:
  - **fun** The phone functionality setting. The value and meaning of this varies by module; check your documentation.
  - **reset** True to reset the module before changing the functionality.
- **Return**: True if the phone functionality was successfully changed, false otherwise.

### Generic network functions

#### function getRegistrationStatus()

<a id="a75286fdda3bb1672f1c88a06d010c04d"></a>&#8203;

```cpp
regStatusType getRegistrationStatus()
```

- **Return**: The modem-specific registration status value.

#### function isNetworkConnected()

<a id="ac6923f6667d67ec47e88a15d34d365fe"></a>&#8203;

```cpp
bool isNetworkConnected()
```

- **Return**: True if the module is connected to the network, false otherwise.

#### function waitForNetwork(uint32_t, bool)

<a id="a8cdad3a71c520124dd1d5aed16ee726b"></a>&#8203;

```cpp
bool waitForNetwork(uint32_t timeout_ms = 60000L, bool check_signal = false)
```

- **Parameters**:
  - **timeout_ms** The time to wait for attachment in milliseconds. Optional with a default value of 1 minute.
  - **check_signal** True to alternate between checking for connection and checking the signal strength.
- **Return**: True if the module is now connected to the network, false otherwise.

#### function getSignalQuality()

<a id="a714c21a155a823bb32a7be87fde815bd"></a>&#8203;

```cpp
int16_t getSignalQuality()
```

This is often a "CSQ" value ranging from 0 to 32, but may be an RSSI or a percent.

- **Return**: The signal quality

#### function getLocalIP()

<a id="a69cbe284005cf8831b0155f5ba721d87"></a>&#8203;

```cpp
String getLocalIP()
```

- **Return**: The local IP address

#### function localIP()

<a id="ab6aae9d6513ea9496f79704367eeff44"></a>&#8203;

```cpp
IPAddress localIP()
```

- **Return**: The local IP address

### Utilities

#### function streamPrint(T)

<a id="a03866a35c711956553c8acf7fd84aed4"></a>&#8203;

```cpp
template <typename T>
void streamPrint(T last)
```

- **Parameters**:
  - **last** The value to write.
- **Template Parameters**:
  - **T**

#### function streamPrint(T, Args...)

<a id="a571ab0adb68e9ccf086d93d13f8fa9f3"></a>&#8203;

```cpp
template <typename T, typename... Args>
void streamPrint(T head, Args... tail)
```

- **Parameters**:
  - **head** The first value to write.
  - **tail** The remaining values to write.
- **Template Parameters**:
  - **T**
  - **Args**

#### function streamWrite(const char \*, uint16_t)

<a id="a2c3e4abbc6c1b8550bb216bc05dbc1e5"></a>&#8203;

```cpp
void streamWrite(const char * data, uint16_t len)
```

- **Parameters**:
  - **data** Pointer to the data in RAM.
  - **len** The number of bytes to write.

#### function streamClear()

<a id="a7879aad8a0f9def7cd8d7450800b2d64"></a>&#8203;

```cpp
void streamClear()
```

> [!WARNING]
> Never call this inside of a [waitResponse()](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b) call or a URC parser!

<!-- end alert -->

**Todo**: [todo](todo.html#_todo000023)

#### function streamDump(int16_t)

<a id="a20ccc061bab4e038a8800c244e761ecd"></a>&#8203;

```cpp
void streamDump(int16_t expected_len)
```

This is good for discarding an expected number of characters from the stream without waiting a full timeout for each character.

**Todo**: [todo](todo.html#_todo000024)

- **Parameters**:
  - **expected_len** The number of characters to discard from the stream.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
