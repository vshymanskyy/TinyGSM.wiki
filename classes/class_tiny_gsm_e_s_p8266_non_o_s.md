---
title: TinyGsmESP8266NonOS
---

# TinyGsmESP8266NonOS (class)

**Module:** **[TinyGsmESP8266NonOS](class_tiny_gsm_e_s_p8266_non_o_s.html)**

Class for the Espressif ESP8266 modem, which is a Wi-Fi module with SSL support.



> [!WARNING]
> This class is used to communicate with a module that has been programmed with the non-OS based AT command firmware. If you're using this, please update your module. It's quite outdated.

`#include <src/TinyGsmClientESP8266NonOS.h>`

Inherits from TinyGsmEspressif&lt;TinyGsmESP8266NonOS, TinyGsmESP8266NonOSModemConfig&gt;, TinyGsmTCP&lt;TinyGsmESP8266NonOS, TinyGsmESP8266NonOSTcpConfig&gt;

## Public Types

|                | Name           |
| -------------- | -------------- |
| class | GsmClientESP8266NonOS <br>Inner client. |
| class | TinyGsmESP8266NonOS::GsmClientSecureESP8266NonOS <br>Inner secure client. |
| typedef typename [ModemConfig::RegStatus](../modules/group__espressif__esp8266__nonos.md#ga80b205ca7c2feeadab267cf0bc853171) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |

## Basic functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[begin](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)**(const char * pin = nullptr) <br>Sets up the GSM module. |
| bool | **[init](class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)**(const char * pin = nullptr) <br>Sets up the GSM module. |
| void | **[sendAT](class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)**(Args... cmd) <br>Recursive variadic template to send AT commands. |
| bool | **[setBaud](class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)**(uint32_t baud) <br>Set the module baud rate. |
| bool | **[setDefaultBaud](class_tiny_gsm_modem.md#ac0a4b1d359f20a7bf54667858141b591)**(uint32_t baud) <br>Set the default baud rate for the modem, ie, the baud rate that the modem will use after a reset or power cycle. |
| bool | **[forceModemBaud](class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)**(StreamObject & at_serial, uint32_t targetBaud) <br>Attempt to set the modem baud rate by trying set the command to change the baud rate to various common baud rates and seeing if the modem responds to AT commands at that baud rate. |
| bool | **[testAT](class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)**(uint32_t timeout_ms = 10000L) <br>Test response to AT commands. |
| int8_t | **[waitResponse](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)**(uint32_t timeout_ms, String & data, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = <a href="struct_tiny_gsm_modem_config_preset.html#a50e1676b71360a06d5fa70da58021658" class="m-doc">ModemConfig::<wbr />GSM_OK</a>, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = <a href="struct_tiny_gsm_modem_config_preset.html#ac0ad8f1d209af52405adf767c46cff52" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr) <br>Listen for responses to commands and handle URCs. |
| String | **[getConfiguredModem](class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)**() <br>Gets the configured modem manufacture and model based on the compile-time traits. |
| String | **[getModemInfo](class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)**() <br>Asks for modem information via the 3GPP TS 27.007 standard ATI command. |
| String | **[getModemName](class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)**() <br>Get the modem name - a combination of the manufacturer and model, as the modem calls itself. |
| String | **[getModemManufacturer](class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)**() <br>Get the modem manufacturer. |
| String | **[getModemModel](class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)**() <br>Get the modem model. |
| String | **[getModemRevision](class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)**() <br>Get the modem revision information. |
| String | **[getModemSerialNumber](class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)**() <br>Get the modem serial number. |
| bool | **[factoryDefault](class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)**() <br>Reset the module to factory defaults. |

## Power functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[restart](class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)**(const char * pin = nullptr) <br>Restart the module. |
| bool | **[poweroff](class_tiny_gsm_modem.md#ab46d127fe8c4352aa21925e429c799d0)**() <br>Power off the module. |
| bool | **[powerOff](class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)**() <br>Power off the module. |
| bool | **[radioOff](class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)**() <br>Turn off the module radio. |
| bool | **[sleepEnable](class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)**(bool enable = true) <br>Enable sleep on the module. |
| bool | **[setPhoneFunctionality](class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)**(uint8_t fun, bool reset = false) <br>Set the phone functionality. |

## Generic network functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| regStatusType | **[getRegistrationStatus](class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)**() <br>Get the modem registration status on the network. |
| bool | **[isNetworkConnected](class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)**() <br>Confirm whether the module is currently connected to the GSM/GPRS/LTE network. |
| bool | **[waitForNetwork](class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)**(uint32_t timeout_ms = 60000L, bool check_signal = false) <br>Wait until the module has connected to the network. |
| int16_t | **[getSignalQuality](class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)**() <br>Get the signal quality report. |
| String | **[getLocalIP](class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)**() <br>Get the Local IP address assigned to the module by the network as a String. |
| IPAddress | **[localIP](class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)**() <br>Get the Local IP address assigned to the module by the network as an IPAddress object. |

## Utilities



### Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[streamWrite](class_tiny_gsm_modem.md#aa03b38efd4eb8437c9e5ed92aac89742)**(T last) <br>Write a value to the modem stream. |
| void | **[streamClear](class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)**() <br>Clear the modem stream attempting to parse any URC&#x27;s in it. |
| void | **[streamDump](class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)**(int16_t expected_len) <br>Dump the modem stream, completely discarding any data in it without attempting to parse any URC&#x27;s in it. |

## WiFi functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[networkConnect](class_tiny_gsm_wifi.md#afdbf9f1bbd066ebfe1733b65f1bd6571)**(const char * ssid, const char * pwd) <br>Connect to a WiFi network. |
| bool | **[networkDisconnect](class_tiny_gsm_wifi.md#ad361ae16422d411d86dec9964678cb87)**() <br>Disconnect from the WiFi network. |

## Socket listening functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[maintain](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)**() <br>Maintain the modem connection and check for incoming data. |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Stream & | **[stream](class_tiny_gsm_espressif.md#a08afa97196cd984de6172824cd4cd901)** <br>Stream used to communicate with the modem. |

## Public Types Documentation

### classGsmClientESP8266NonOS


### classTinyGsmESP8266NonOS::GsmClientSecureESP8266NonOS


### typedefregStatusType
<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>

```cpp
;
```



## Public Attributes Documentation

### variablestream
<a id="a08afa97196cd984de6172824cd4cd901"></a>

```cpp
Stream & stream;
```



## Public Functions Documentation

### Basic functions



#### functionbegin
<a id="ae4397a65939a770e478e29c718d13e59"></a>

```cpp
bool begin(const char * pin = nullptr)

```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### functioninit
<a id="a27f7f71fb1a2008dc57f6d454564022c"></a>

```cpp
bool init(const char * pin = nullptr)

```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### functionsendAT
<a id="afa190e606feb7831c86094577064d2e6"></a>

```cpp
void sendAT(Args... cmd)

```



- **Parameters**:
  - **cmd** The commands to send

#### functionsetBaud
<a id="a279bffb4e905f1150dadab726e8482f2"></a>

```cpp
bool setBaud(uint32_t baud)

```





> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and begin() the serial object.

- **Parameters**:
  - **baud** The baud rate to use
- **Return**: True if the baud rate was set successfully, false otherwise.

#### functionsetDefaultBaud
<a id="ac0a4b1d359f20a7bf54667858141b591"></a>

```cpp
bool setDefaultBaud(uint32_t baud)

```



- **Parameters**:
  - **baud** The baud rate to set the modem to use after a reset or power cycle.
- **Return**: True if the command was successful, false otherwise.

#### functionforceModemBaud
<a id="a0ff68001b77fed375db7e048bc5ab5f4"></a>

```cpp
bool forceModemBaud(StreamObject & at_serial, uint32_t targetBaud)

```


Unlike TinyGsmAutoBaud, this function will try to set the baud rate on the modem and will attempt to communicate with the modem at the new baud rate whether or not it gets a response at the old baud rate. This is useful in cases where the modem is set to a baud rate that is just a little too fast for the processor, where you might get a response but it will be garbled and not recognized as a response, because in this case you still want to try to set the baud rate.





> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and [begin()](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59) the serial object.

- **Parameters**:
  - **at_serial** The serial object to use for communicating with the modem
  - **targetBaud** The final baud rate to try to set the modem to
- **Return**: True if the modem responded after the baud rate was set, false otherwise.

#### functiontestAT
<a id="a5bfedec6b19edfbcbc0a5832fff7d603"></a>

```cpp
bool testAT(uint32_t timeout_ms = 10000L)

```



- **Parameters**:
  - **timeout_ms** the amount of time to test for; optional with a default value of 10s.
- **Return**: True if the module responded to AT commands, false otherwise.

#### functionwaitResponse
<a id="a4416426fc61492fcb761139b85f1535b"></a>

```cpp
int8_t waitResponse(uint32_t timeout_ms, String & data, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r1 = <a href="struct_tiny_gsm_modem_config_preset.html#a50e1676b71360a06d5fa70da58021658" class="m-doc">ModemConfig::<wbr />GSM_OK</a>, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r2 = <a href="struct_tiny_gsm_modem_config_preset.html#ac0ad8f1d209af52405adf767c46cff52" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r3 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r4 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r5 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r6 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r7 = nullptr, [GsmConstStr](../files/_tiny_gsm_common_8h.md#a9c8c9c8249f99863e157f8fae76e7cab) r8 = nullptr)

```



- **Parameters**:
  - **timeout_ms** The time to wait for a response
  - **data** A string of data to fill in with response results
  - **r1** The first output to test against, optional with a default value of &quot;OK&quot;
  - **r2** The second output to test against, optional with a default value of &quot;ERROR&quot;
  - **r3** The third output to test against, optional with a default value of nullptr
  - **r4** The fourth output to test against, optional with a default value of nullptr
  - **r5** The fifth output to test against, optional with a default value of nullptr
  - **r6** The sixth output to test against, optional with a default value of nullptr
  - **r7** The seventh output to test against, optional with a default value of nullptr
  - **r8** The eighth output to test against, optional with a default value of nullptr
- **Return**: the index of the response input

#### functiongetConfiguredModem
<a id="a2f9a76aa8ef51867e560196a8261c170"></a>

```cpp
String getConfiguredModem()

```



> [!TIP]
> This does **not** query the modem for its actual manufacture and model, but rather returns the values that were set at compile time.

- **Return**: The configured modem manufacture and model based on the compile-time traits.

#### functiongetModemInfo
<a id="a587c942eefa8b4905da4cfaf79d04c53"></a>

```cpp
String getModemInfo()

```



> [!NOTE]
> The actual value and style of the response is quite varied

- **Return**: Some info about the GSM module.

#### functiongetModemName
<a id="a500246b8d736f654ffd91db17664e42a"></a>

```cpp
String getModemName()

```



- **Return**: The modem name

#### functiongetModemManufacturer
<a id="a3bf0eb3d18cefc70a0277103719873aa"></a>

```cpp
String getModemManufacturer()

```



- **Return**: The modem manufacturer

#### functiongetModemModel
<a id="ae0ca787c0bb16776f3b326a899c39d4e"></a>

```cpp
String getModemModel()

```



- **Return**: The modem model, as it calls itself

#### functiongetModemRevision
<a id="a748dce8b32f1a5d4ca0f9bf9a5ea55a2"></a>

```cpp
String getModemRevision()

```


What is returned as the revision may be either a hardware or a firmware version or some combination of both.

- **Return**: The modem revision information

#### functiongetModemSerialNumber
<a id="a3a13f308ec6beb7e2a270d1ece67978e"></a>

```cpp
String getModemSerialNumber()

```


This is usually equivalent to the IMEI for cellular modems and the MAC address for WiFi modems.

- **Return**: The modem serial number

#### functionfactoryDefault
<a id="a229a18e6a1226a51301ba3a41f75947d"></a>

```cpp
bool factoryDefault()

```


This generally restarts the module as well.

- **Return**: True if the module successfully reset to default, false otherwise.

### Power functions



#### functionrestart
<a id="a986567555e19bc82fc3f4f154f89de40"></a>

```cpp
bool restart(const char * pin = nullptr)

```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was successfully restarted, false otherwise.

#### functionpoweroff
<a id="ab46d127fe8c4352aa21925e429c799d0"></a>

```cpp
bool poweroff()

```



**Deprecated**: [deprecated](deprecated.html#_deprecated000001)

- **Deprecated**:
deprecated
- **Return**: True if the module was successfully powered down, false otherwise.

#### functionpowerOff
<a id="ac6d0ce36377992e00b0d38c5cb1a9126"></a>

```cpp
bool powerOff()

```



- **Return**: True if the module was successfully powered down, false otherwise.

#### functionradioOff
<a id="a084efec47f33f71933c2084bf4c3fead"></a>

```cpp
bool radioOff()

```



- **Return**: True if the module radio was successfully turned off, false otherwise.

#### functionsleepEnable
<a id="ae293a3c9ef0c55ce7dbc05a29dd5c3a7"></a>

```cpp
bool sleepEnable(bool enable = true)

```


For some modules this immediately puts the module to sleep, for others this sets them to be able to sleep based on pin levels.

- **Parameters**:
  - **enable** True to enable sleep, false to disable
- **Return**: True if sleep was successfully enabled or disabled, false otherwise.

#### functionsetPhoneFunctionality
<a id="a496f2e6fb026bea432f2f3d31b50d2be"></a>

```cpp
bool setPhoneFunctionality(uint8_t fun, bool reset = false)

```



- **Parameters**:
  - **fun** The phone functionality setting. The value and meaning of this varies by module; check your documentation.
  - **reset** True to reset the module before changing the functionality.
- **Return**: True if the phone functionality was successfully changed, false otherwise.

### Generic network functions



#### functiongetRegistrationStatus
<a id="a75286fdda3bb1672f1c88a06d010c04d"></a>

```cpp
regStatusType getRegistrationStatus()

```



- **Return**: The modem-specific registration status value.

#### functionisNetworkConnected
<a id="ac6923f6667d67ec47e88a15d34d365fe"></a>

```cpp
bool isNetworkConnected()

```



- **Return**: True if the module is connected to the network, false otherwise.

#### functionwaitForNetwork
<a id="a8cdad3a71c520124dd1d5aed16ee726b"></a>

```cpp
bool waitForNetwork(uint32_t timeout_ms = 60000L, bool check_signal = false)

```



- **Parameters**:
  - **timeout_ms** The time to wait for attachment in milliseconds. Optional with a default value of 1 minute.
  - **check_signal** True to alternate between checking for connection and checking the signal strength.
- **Return**: True if the module is now connected to the network, false otherwise.

#### functiongetSignalQuality
<a id="a714c21a155a823bb32a7be87fde815bd"></a>

```cpp
int16_t getSignalQuality()

```


This is often a "CSQ" value ranging from 0 to 32, but may be an RSSI or a percent.

- **Return**: The signal quality

#### functiongetLocalIP
<a id="a69cbe284005cf8831b0155f5ba721d87"></a>

```cpp
String getLocalIP()

```



- **Return**: The local IP address

#### functionlocalIP
<a id="ab6aae9d6513ea9496f79704367eeff44"></a>

```cpp
IPAddress localIP()

```



- **Return**: The local IP address

### Utilities



#### functionstreamWrite
<a id="aa03b38efd4eb8437c9e5ed92aac89742"></a>

```cpp
void streamWrite(T last)

```



- **Parameters**:
  - **last** The value to write.

#### functionstreamClear
<a id="a7879aad8a0f9def7cd8d7450800b2d64"></a>

```cpp
void streamClear()

```



> [!WARNING]
> Never call this inside of a [waitResponse()](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b) call or a URC parser!

**Todo**: [todo](todo.html#_todo000022)

#### functionstreamDump
<a id="a20ccc061bab4e038a8800c244e761ecd"></a>

```cpp
void streamDump(int16_t expected_len)

```


This is good for discarding an expected number of characters from the stream without waiting a full timeout for each character.


**Todo**: [todo](todo.html#_todo000023)

- **Parameters**:
  - **expected_len** The number of characters to discard from the stream.

### WiFi functions



#### functionnetworkConnect
<a id="afdbf9f1bbd066ebfe1733b65f1bd6571"></a>

```cpp
bool networkConnect(const char * ssid, const char * pwd)

```



- **Parameters**:
  - **ssid** The SSID of the WiFi network
  - **pwd** The password of the WiFi network
- **Return**: True if successfully connected to the WiFi network, false otherwise.

#### functionnetworkDisconnect
<a id="ad361ae16422d411d86dec9964678cb87"></a>

```cpp
bool networkDisconnect()

```



- **Return**: True if successfully disconnected from the WiFi network, false otherwise.

### Socket listening functions



#### functionmaintain
<a id="a35e2f8d26fd77dd0c217631b153d41bc"></a>

```cpp
void maintain()

```



-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
