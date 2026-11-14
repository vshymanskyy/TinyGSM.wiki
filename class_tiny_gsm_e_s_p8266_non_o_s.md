<!--
---
title: "TinyGsmESP8266NonOS"
description: "Class for the Espressif ESP8266 modem, which is a Wi-Fi module with SSL support."
id: "class_tiny_gsm_e_s_p8266_non_o_s"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/modems/TinyGsmClientESP8266NonOS.h"
source_line: 127
generated_at: "2026-11-13"
---
-->

# TinyGsmESP8266NonOS (class)

**Module:** **[TinyGsmESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s.html)**
Class for the Espressif ESP8266 modem, which is a Wi-Fi module with SSL support.

> [!WARNING]
> This class is used to communicate with a module that has been programmed with the non-OS based AT command firmware. If you're using this, please update your module. It's quite outdated.

<!-- end alert -->

`#include <src/modems/TinyGsmClientESP8266NonOS.h>`

Inherits from TinyGsmEspressif&lt;TinyGsmESP8266NonOS, TinyGsmESP8266NonOSModemConfig&gt;, TinyGsmTCP&lt;TinyGsmESP8266NonOS, TinyGsmESP8266NonOSTcpConfig&gt;

## Public Types

| | Name |
| --- | --- |
| class | GsmClientESP8266NonOS |
| class | TinyGsmESP8266NonOS::GsmClientSecureESP8266NonOS |
| typedef [GsmClientESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_e_s_p8266_non_o_s.md) | [TinyGsmClient](#a71062a58f56455be4e0006b9d835ce3e)<br>Arduino Client type for this modem. |
| typedef [GsmClientSecureESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_secure_e_s_p8266_non_o_s.md) | [TinyGsmClientSecure](#a6a8f423f744fca7c6fa0933d922dcf68)<br>Secure Arduino Client type for this modem. |
| typedef typename [ModemConfig::RegStatus](group__espressif__esp8266__nonos.md#ga80b205ca7c2feeadab267cf0bc853171) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |

## Basic functions

| | Name |
| --- | --- |
| bool | **[begin](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)**(const char \* pin = nullptr)<br>Sets up the GSM module. |
| bool | **[init](class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)**(const char \* pin = nullptr)<br>Sets up the GSM module. |
| void | **[sendAT](class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)**(Args... cmd)<br>Recursive variadic template to send AT commands. |
| bool | **[setBaud](class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)**(uint32_t baud)<br>Set the module baud rate. |
| bool | **[setDefaultBaud](class_tiny_gsm_modem.md#ac0a4b1d359f20a7bf54667858141b591)**(uint32_t baud)<br>Set the default baud rate for the modem, ie, the baud rate that the modem will use after a reset or power cycle. |
| bool | **[forceModemBaud](class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)**(StreamObject & at_serial, uint32_t targetBaud)<br>Attempt to set the modem baud rate by trying set the command to change the baud rate to various common baud rates and seeing if the modem responds to AT commands at that baud rate. |
| bool | **[testAT](class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)**(uint32_t timeout_ms = 10000L)<br>Test response to AT commands. |
| int8_t | **[waitResponse](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)**(uint32_t timeout_ms, String & data, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = <a href="struct_tiny_gsm_modem_config_preset.html#a50e1676b71360a06d5fa70da58021658" class="m-doc">ModemConfig::<wbr />GSM_OK</a>, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = <a href="struct_tiny_gsm_modem_config_preset.html#ac0ad8f1d209af52405adf767c46cff52" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr)<br>Listen for responses to commands and handle URCs. |
| String | **[getConfiguredModem](class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)**()<br>Gets the configured modem manufacture and model based on the compile-time traits. |
| String | **[getModemInfo](class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)**()<br>Asks for modem information via the 3GPP TS 27.007 standard ATI command. |
| String | **[getModemName](class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)**()<br>Get the modem name - a combination of the manufacturer and model, as the modem calls itself. |
| String | **[getModemManufacturer](class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)**()<br>Get the modem manufacturer. |
| String | **[getModemModel](class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)**()<br>Get the modem model. |
| String | **[getModemRevision](class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)**()<br>Get the modem revision information. |
| String | **[getModemSerialNumber](class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)**()<br>Get the modem serial number. |
| bool | **[factoryDefault](class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)**()<br>Reset the module to factory defaults. |

## Power functions

| | Name |
| --- | --- |
| bool | **[restart](class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)**(const char \* pin = nullptr)<br>Restart the module. |
| bool | **[poweroff](class_tiny_gsm_modem.md#ab46d127fe8c4352aa21925e429c799d0)**()<br>Power off the module. |
| bool | **[powerOff](class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)**()<br>Power off the module. |
| bool | **[radioOff](class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)**()<br>Turn off the module radio. |
| bool | **[sleepEnable](class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)**(bool enable = true)<br>Enable sleep on the module. |
| bool | **[setPhoneFunctionality](class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)**(uint8_t fun, bool reset = false)<br>Set the phone functionality. |

## Generic network functions

| | Name |
| --- | --- |
| regStatusType | **[getRegistrationStatus](class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)**()<br>Get the modem registration status on the network. |
| bool | **[isNetworkConnected](class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)**()<br>Confirm whether the module is currently connected to the cellular data (GSM/GPRS/eGPRS/EPS/LTE, etc) network. |
| bool | **[waitForNetwork](class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)**(uint32_t timeout_ms = 60000L, bool check_signal = false)<br>Wait until the module has connected to the network. |
| int16_t | **[getSignalQuality](class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)**()<br>Get the signal quality report. |
| String | **[getLocalIP](class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)**()<br>Get the Local IP address assigned to the module by the network as a String. |
| IPAddress | **[localIP](class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)**()<br>Get the Local IP address assigned to the module by the network as an IPAddress object. |

## Utilities

| | Name |
| --- | --- |
| void | **[streamPrint](class_tiny_gsm_modem.md#a03866a35c711956553c8acf7fd84aed4)**(T last)<br>Write a value to the modem stream. |
| void | **[streamWrite](class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)**(const char \* data, uint16_t len)<br>Write length-delimited data from RAM to the modem stream. |
| void | **[streamClear](class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)**()<br>Clear the modem stream attempting to parse any URC's in it. |
| void | **[streamDump](class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)**(int16_t expected_len)<br>Dump the modem stream, completely discarding any data in it without attempting to parse any URC's in it. |

## WiFi functions

| | Name |
| --- | --- |
| bool | **[networkConnect](class_tiny_gsm_wifi.md#afdbf9f1bbd066ebfe1733b65f1bd6571)**(const char \* ssid, const char \* pwd)<br>Connect to a WiFi network. |
| bool | **[networkDisconnect](class_tiny_gsm_wifi.md#ad361ae16422d411d86dec9964678cb87)**()<br>Disconnect from the WiFi network. |

## Socket listening functions

| | Name |
| --- | --- |
| void | **[maintain](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)**()<br>Maintain the modem connection and check for incoming data. |
| uint8_t | **[findFirstUnassignedMux](class_tiny_gsm_t_c_p.md#adbba649e6d8ebc2bf4ff4070c74cb37a)**(uint8_t availableMuxCount = <a href="struct_tiny_gsm_tcp_config_preset.html#a1ffc8e0be441e7343abad5e2846a3114" class="m-doc">TcpConfig::<wbr />kMuxCount</a>)<br>Find the number of the first unassigned mux socket. |
| [GsmClient](class_gsm_client.md)< [TinyGsmESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s.md), [TinyGsmESP8266NonOSTcpConfig](struct_tiny_gsm_e_s_p8266_non_o_s_tcp_config.md) > \* | **[getClient](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7)**(uint8_t mux)<br>Look up the client registered at a mux socket. |
| [GsmClient](class_gsm_client.md)< [TinyGsmESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s.md), [TinyGsmESP8266NonOSTcpConfig](struct_tiny_gsm_e_s_p8266_non_o_s_tcp_config.md) > \* | **[findFirstClient](class_tiny_gsm_t_c_p.md#a81c81c9e07dd8eb6f866c42cecb5390c)**(bool secure)<br>Find the first registered client of the requested type. |
| [GsmClient](class_gsm_client.md)< [TinyGsmESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s.md), [TinyGsmESP8266NonOSTcpConfig](struct_tiny_gsm_e_s_p8266_non_o_s_tcp_config.md) > \* | **[findFirstIdleClient](class_tiny_gsm_t_c_p.md#aeb74dfa556c997d9e5cae77fefb62978)**(bool secure)<br>Find the first idle registered client of the requested type. |

## Public Attributes

| | Name |
| --- | --- |
| Stream & | **[stream](class_tiny_gsm_espressif.md#a08afa97196cd984de6172824cd4cd901)**<br>Stream used to communicate with the modem. |

## Public Types Documentation

### class GsmClientESP8266NonOS

### class TinyGsmESP8266NonOS::GsmClientSecureESP8266NonOS

### typedef TinyGsmClient

<a id="a71062a58f56455be4e0006b9d835ce3e"></a>&#8203;

```cpp
;
```

### typedef TinyGsmClientSecure

<a id="a6a8f423f744fca7c6fa0933d922dcf68"></a>&#8203;

```cpp
;
```

### typedef regStatusType

<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>&#8203;

```cpp
;
```

## Public Attributes Documentation

### variable stream

<a id="a08afa97196cd984de6172824cd4cd901"></a>&#8203;

```cpp
Stream & stream;
```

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
void sendAT(Args... cmd)
```

- **Parameters**:
  - **cmd** The commands to send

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
bool forceModemBaud(StreamObject & at_serial, uint32_t targetBaud)
```

Unlike TinyGsmAutoBaud, this function will try to set the baud rate on the modem and will attempt to communicate with the modem at the new baud rate whether or not it gets a response at the old baud rate. This is useful in cases where the modem is set to a baud rate that is just a little too fast for the processor, where you might get a response but it will be garbled and not recognized as a response, because in this case you still want to try to set the baud rate.

> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and [begin()](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59) the serial object.

<!-- end alert -->

- **Parameters**:
  - **at_serial** The serial object to use for communicating with the modem
  - **targetBaud** The final baud rate to try to set the modem to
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
int8_t waitResponse(uint32_t timeout_ms, String & data, GsmConstStr r1 = <a href="struct_tiny_gsm_modem_config_preset.html#a50e1676b71360a06d5fa70da58021658" class="m-doc">ModemConfig::<wbr />GSM_OK</a>, GsmConstStr r2 = <a href="struct_tiny_gsm_modem_config_preset.html#ac0ad8f1d209af52405adf767c46cff52" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>, GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)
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

- **Return**: The signal quality, or -9999 if the modem does not respond or the response is invalid.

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
void streamPrint(T last)
```

- **Parameters**:
  - **last** The value to write.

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

**Todo**: [todo](todo.html#_todo000002)

#### function streamDump(int16_t)

<a id="a20ccc061bab4e038a8800c244e761ecd"></a>&#8203;

```cpp
void streamDump(int16_t expected_len)
```

This is good for discarding an expected number of characters from the stream without waiting a full timeout for each character.

**Todo**: [todo](todo.html#_todo000003)

- **Parameters**:
  - **expected_len** The number of characters to discard from the stream.

### WiFi functions

#### function networkConnect(const char \*, const char \*)

<a id="afdbf9f1bbd066ebfe1733b65f1bd6571"></a>&#8203;

```cpp
bool networkConnect(const char * ssid, const char * pwd)
```

- **Parameters**:
  - **ssid** The SSID of the WiFi network
  - **pwd** The password of the WiFi network
- **Return**: True if successfully connected to the WiFi network, false otherwise.

#### function networkDisconnect()

<a id="ad361ae16422d411d86dec9964678cb87"></a>&#8203;

```cpp
bool networkDisconnect()
```

- **Return**: True if successfully disconnected from the WiFi network, false otherwise.

### Socket listening functions

#### function maintain()

<a id="a35e2f8d26fd77dd0c217631b153d41bc"></a>&#8203;

```cpp
void maintain()
```

#### function findFirstUnassignedMux(uint8_t)

<a id="adbba649e6d8ebc2bf4ff4070c74cb37a"></a>&#8203;

```cpp
uint8_t findFirstUnassignedMux(uint8_t availableMuxCount = <a href="struct_tiny_gsm_tcp_config_preset.html#a1ffc8e0be441e7343abad5e2846a3114" class="m-doc">TcpConfig::<wbr />kMuxCount</a>)
```

> [!NOTE]
> This returns an unsigned int instead of a signed int to be easily comparable with the socket mux value, which is also unsigned.

<!-- end alert -->

- **Parameters**:
  - **availableMuxCount** The number of socket positions to search.
- **Return**: The mux number of the first unassigned socket, or 255 (0xFF, static_cast&lt;uint8_t&gt;(-1)) if all searched sockets are assigned

#### function getClient(uint8_t)

<a id="a7b43cb1f2bb66a49328df806d5fee8a7"></a>&#8203;

```cpp
GsmClient< TinyGsmESP8266NonOS, TinyGsmESP8266NonOSTcpConfig > * getClient(uint8_t mux)
```

The returned pointer is borrowed from the application-owned client registry. It becomes invalid if that client is destroyed, detached, or reinitialized.

- **Parameters**:
  - **mux** The zero-indexed position in the modem's socket array.
- **Return**: The registered client, or <code>nullptr</code> if the mux is invalid or no client is registered there.

#### function findFirstClient(bool)

<a id="a81c81c9e07dd8eb6f866c42cecb5390c"></a>&#8203;

```cpp
GsmClient< TinyGsmESP8266NonOS, TinyGsmESP8266NonOSTcpConfig > * findFirstClient(bool secure)
```

This performs only a local socket-array search and does not communicate with the modem. For dynamic-mux modems, the array contains only clients whose mux has already been assigned and registered during a connection. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching registered client, or <code>nullptr</code> if none is registered.

#### function findFirstIdleClient(bool)

<a id="aeb74dfa556c997d9e5cae77fefb62978"></a>&#8203;

```cpp
GsmClient< TinyGsmESP8266NonOS, TinyGsmESP8266NonOSTcpConfig > * findFirstIdleClient(bool secure)
```

This helper applies only to static-mux modems. Calling connected() may communicate with the modem while checking whether a matching client is idle. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching disconnected client, or <code>nullptr</code> if none is available or the modem uses dynamic mux assignment.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
