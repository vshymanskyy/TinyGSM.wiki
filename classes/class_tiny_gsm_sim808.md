---
title: TinyGsmSim808
---

# TinyGsmSim808 (class)

**Module:** **[TinyGsmSim800](class_tiny_gsm_sim800.html)** **/** **[TinyGsmSim808](class_tiny_gsm_sim808.html)**

Class for the SIMCOM SIM808 and SIM868, which extends the SIM800 with GPS and Bluetooth support.

`#include <src/TinyGsmClientSIM808.h>`

Inherits from TinyGsmSim800, TinyGsmGPS&lt;TinyGsmSim808&gt;, TinyGsmBluetooth&lt;TinyGsmSim808&gt;

## Public Types

|                | Name           |
| -------------- | -------------- |
| typedef [TinyGsmSim800ModemConfig](struct_tiny_gsm_sim800_modem_config.md) | [ModemConfig](class_tiny_gsm_sim800.md#ac9501be94c1877cf15540f911961c464) |
| typedef [TinyGsmSim800TcpConfig](struct_tiny_gsm_sim800_tcp_config.md) | [TcpConfig](class_tiny_gsm_sim800.md#a1d0366af20c62a995129a52c9f46176b) |
| typedef typename [ModemConfig::RegStatus](../modules/group__simcom__sim800.md#gad0290ebdedc8f50a17bb6b2fe74fadb0) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |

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

## SIM card functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[simUnlock](class_tiny_gsm_g_p_r_s.md#a466fae623fa90d89e3b899f8ad9b6770)**(const char * pin) <br>Unlock the SIM card with a PIN code. |
| String | **[getSimCCID](class_tiny_gsm_g_p_r_s.md#a8ba9e16bbba657b10ebb7da122c21d54)**() <br>Get the SIM card&#x27;s CCID via AT+CCID. |
| String | **[getIMEI](class_tiny_gsm_g_p_r_s.md#a27acb4e97886f54e2d741c5554a25aa4)**() <br>Get the modem&#x27;s TA Serial Number Identification (IMEI) via AT+GSN. |
| String | **[getIMSI](class_tiny_gsm_g_p_r_s.md#a33c0b782e1076262c262063857d648a2)**() <br>Get the modem&#x27;s International Mobile Subscriber Identity (IMSI) via AT+CIMI. |
| [SimStatus](../files/_tiny_gsm_g_p_r_s_8tpp.md#a88faf9e645594ddb7300d159bc0fe5e0) | **[getSimStatus](class_tiny_gsm_g_p_r_s.md#a04fe0ca24dc592e8e564c9669fd4a314)**(uint32_t timeout_ms = 10000L) <br>Get the SIM card status. |

## GPRS functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[gprsConnect](class_tiny_gsm_g_p_r_s.md#a23ddc191f39cb31d183d91bc89b4bd44)**(const char * apn, const char * user = nullptr, const char * pwd = nullptr) <br>Connect to a GPRS network. |
| bool | **[gprsDisconnect](class_tiny_gsm_g_p_r_s.md#aa6decbde976ddbdee7e0d5a0047f46da)**() <br>Disconnect from the GPRS network. |
| bool | **[isGprsConnected](class_tiny_gsm_g_p_r_s.md#a047ca5d9e0d99bcc87e5dbce11403aec)**() <br>Check if currently attached to GPRS/EPS service. |
| String | **[getOperator](class_tiny_gsm_g_p_r_s.md#aa80d4559b92f4ab0d4a1142013364821)**() <br>Get the current network operator. |
| String | **[getProvider](class_tiny_gsm_g_p_r_s.md#ab7e7f9a40980a4430c9320f307c0713d)**() <br>Get the current network provider. |

## Socket listening functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| void | **[maintain](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)**() <br>Maintain the modem connection and check for incoming data. |

## Phone call functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[callAnswer](class_tiny_gsm_calling.md#a6b4a239a88045684c75450ba1fed7357)**() <br>Answer an incoming phone call. |
| bool | **[callNumber](class_tiny_gsm_calling.md#ac37617522cec7757a026ff4afde827e2)**(const String & number) <br>Make a phone call. |
| bool | **[callHangup](class_tiny_gsm_calling.md#ad526aeba6fa6c5cadfc62bf0be261cb7)**() <br>Hang up an in-progress phone call. |
| bool | **[dtmfSend](class_tiny_gsm_calling.md#a8bcc2a98729f0c4fe2b4a67d1a1e3cfc)**(char cmd, int duration_ms = 100) <br>Sent a DTMF (dual tone multi frequency) message over a phone call. |

## Text messaging (SMS) functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[sendUSSD](class_tiny_gsm_s_m_s.md#a0d0e6c715e06650381620ec1417edcfd)**(const String & code) <br>Send a USSD code to the network. |
| bool | **[sendSMS](class_tiny_gsm_s_m_s.md#afbbd31f4c58b16319bef3e3b9e42b5dd)**(const String & number, const String & text) <br>Send an SMS message. |
| bool | **[sendSMS_UTF16](class_tiny_gsm_s_m_s.md#a430127e129d6fb41b643a0364deca94b)**(const char *const number, const void * text, size_t len) <br>Send an SMS message in UTF-16 encoding. |

## GSM location functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[getGsmLocationRaw](class_tiny_gsm_g_s_m_location.md#af00b039ec514996fda8e509f84c48066)**() <br>Get the raw GSM location data. |
| String | **[getGsmLocation](class_tiny_gsm_g_s_m_location.md#a58c3f3447ffd2b0971193c01cd3b249c)**() <br>Get the GSM location data. |
| bool | **[getGsmLocationTime](class_tiny_gsm_g_s_m_location.md#ad75df6e99b6198fa36a881747526b86b)**(int * year, int * month, int * day, int * hour, int * minute, int * second) <br>Get the time attached to the GSM location data. |

## Time functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| String | **[getGSMDateTime](class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)**([TinyGSMDateTimeFormat](../files/_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714) format) <br>Get the Date Time as a String. |
| bool | **[getNetworkTime](class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)**(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone) <br>Get the date and time as parts. |
| bool | **[getNetworkUTCTime](class_tiny_gsm_time.md#ae8e03f2f8c124b8758383ac8c109bc9e)**(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone) <br>Get the date and time as parts in UTC. |
| uint32_t | **[getNetworkEpoch](class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)**([TinyGSM_EpochStart](../files/_tiny_gsm_time_8tpp.md#a5addcc95a1822928505c18c8b9b9a277) epoch = <a href="_tiny_gsm_time_8tpp.html#a5addcc95a1822928505c18c8b9b9a277a15395d0642f86c5992abbca5e56e2b29" class="m-doc">TinyGSM_EpochStart::<wbr />UNIX</a>) <br>Get the Date/Time as an epoch value. |

## NTP server functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[NTPServerSync](class_tiny_gsm_n_t_p.md#a72a863af36cd16f7f0211b1f1f5105e8)**(const char * server = &quot;pool.ntp.org&quot;, int TimeZone = 0) <br>Synchronize the modem with an NTP server. |
| bool | **[waitForTimeSync](class_tiny_gsm_n_t_p.md#a50d239cdcd408a6448ab1e5e1b24504a)**(uint16_t timeout_s = 120) <br>Wait for the modem to synchronize with the NTP server. |

## Battery functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| int16_t | **[getBattVoltage](class_tiny_gsm_battery.md#af41311b4c55dea716a0ef6afd14846ac)**() <br>Get the current battery voltage. |
| int8_t | **[getBattPercent](class_tiny_gsm_battery.md#a349ded65e22bc04beb5dd320b58965d6)**() <br>Get the current battery percent. |
| int8_t | **[getBattChargeState](class_tiny_gsm_battery.md#ac2179871063de50df9e3134a049f68b0)**() <br>Get the battery charging state. |
| bool | **[getBattStats](class_tiny_gsm_battery.md#a0aeea9308d460dcd811089c5821eada3)**(int8_t & chargeState, int8_t & percent, int16_t & milliVolts) <br>Get the all battery state. |

## GPS (GNSS, GLONASS) functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[enableGPS](class_tiny_gsm_g_p_s.md#a2e2ba379f9703e75cd9fcccbaa612b14)**() <br>Enable the GPS module. |
| bool | **[disableGPS](class_tiny_gsm_g_p_s.md#a0a241f7bc6888f1f3029bf05a3eb7447)**() <br>Disable the GPS module. |
| String | **[getGPSraw](class_tiny_gsm_g_p_s.md#a72ee31b48c9c88b9e58e0990a49fc070)**() <br>Get the raw GPS data string. |
| bool | **[getGPS](class_tiny_gsm_g_p_s.md#a74e228fb9ee58595c6d009a1cc1ed299)**(float * lat, float * lon, float * speed = 0, float * alt = 0, int * vsat = 0, int * usat = 0, float * accuracy = 0, int * year = 0, int * month = 0, int * day = 0, int * hour = 0, int * minute = 0, int * second = 0) <br>Get the GPS location data. |
| bool | **[getGPSTime](class_tiny_gsm_g_p_s.md#a80b8c15b45600f4ea898ed3a6050c0d4)**(int * year, int * month, int * day, int * hour, int * minute, int * second) <br>Get the time associated with the GPS data. |
| String | **[setGNSSMode](class_tiny_gsm_g_p_s.md#a06c014af9726e678f7ca075a7861b840)**(uint8_t mode, bool dpo) <br>Set the GNSS mode. |
| uint8_t | **[getGNSSMode](class_tiny_gsm_g_p_s.md#a4890bbf0e624e696509d5fb196d50b3a)**() <br>Get the current GNSS mode. |

## Bluetooth functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[enableBluetooth](class_tiny_gsm_bluetooth.md#a495ebed12f0fd5cda6c42190ee61d815)**() <br>Enable module Bluetooth. |
| bool | **[disableBluetooth](class_tiny_gsm_bluetooth.md#add9a2820b23a6170fbf4e6e42b85f4b7)**() <br>Disable module Bluetooth. |
| bool | **[setBluetoothVisibility](class_tiny_gsm_bluetooth.md#a38291783d84cf0f8eee11d07d147fd79)**(bool visible) <br>Set the Bluetooth visibility. |
| bool | **[setBluetoothHostName](class_tiny_gsm_bluetooth.md#a0be1bed0865059ee233c7aba5ea5073f)**(const char * name) <br>Set the Bluetooth host name. |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[setGsmBusy](class_tiny_gsm_sim800.md#ab50fcc1cb5e17a67b05c379bce14ed8f)**(bool busy = true) <br>Set the busy status of the modem for calling. |
| bool | **[setVolume](class_tiny_gsm_sim800.md#af90e2d9affce2b1e45fbee44083f5d7f)**(uint8_t volume = 50) <br>Set the speaker volume of the modem. |
| uint8_t | **[getVolume](class_tiny_gsm_sim800.md#a7eb9b9d8a54d51b01468fdc752a2c703)**() <br>Get the current speaker volume of the modem. |
| bool | **[setMicVolume](class_tiny_gsm_sim800.md#af9ee2a26211513e6b6d7892da09438f1)**(uint8_t channel, uint8_t level) <br>Set the microphone volume of the modem. |
| bool | **[setAudioChannel](class_tiny_gsm_sim800.md#a2daf484d10571169f2d586caf350dbf9)**(uint8_t channel) <br>Set the audio channel of the modem. |
| bool | **[playToolkitTone](class_tiny_gsm_sim800.md#a14786546fcbd388593e2ba8f77880cbb)**(uint8_t tone, uint32_t duration) <br>Play a toolkit tone on the modem. |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Stream & | **[stream](class_tiny_gsm_sim800.md#a1fedccb117956a95308725f08be5a892)** <br>Stream used to communicate with the modem. |

## Public Types Documentation

### typedefModemConfig
<a id="ac9501be94c1877cf15540f911961c464"></a>

```cpp
;
```



### typedefTcpConfig
<a id="a1d0366af20c62a995129a52c9f46176b"></a>

```cpp
;
```



### typedefregStatusType
<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>

```cpp
;
```



## Public Functions Documentation

### functionsetGsmBusy
<a id="ab50fcc1cb5e17a67b05c379bce14ed8f"></a>

```cpp
bool setGsmBusy(bool busy = true)

```



- **Parameters**:
  - **busy** True to set the modem as busy, false to set it as not busy.
- **Return**: True if the operation was successful, false otherwise.

### functionsetVolume
<a id="af90e2d9affce2b1e45fbee44083f5d7f"></a>

```cpp
bool setVolume(uint8_t volume = 50)

```



- **Parameters**:
  - **volume** The desired volume level (0-100).
- **Return**: True if the operation was successful, false otherwise.

### functiongetVolume
<a id="a7eb9b9d8a54d51b01468fdc752a2c703"></a>

```cpp
uint8_t getVolume()

```



- **Return**: The current volume level (0-100).

### functionsetMicVolume
<a id="af9ee2a26211513e6b6d7892da09438f1"></a>

```cpp
bool setMicVolume(uint8_t channel, uint8_t level)

```



- **Parameters**:
  - **channel** The microphone channel (0-4).
  - **level** The desired volume level (0-100).
- **Return**: True if the operation was successful, false otherwise.

### functionsetAudioChannel
<a id="a2daf484d10571169f2d586caf350dbf9"></a>

```cpp
bool setAudioChannel(uint8_t channel)

```



- **Parameters**:
  - **channel** The desired audio channel.
- **Return**: True if the operation was successful, false otherwise.

### functionplayToolkitTone
<a id="a14786546fcbd388593e2ba8f77880cbb"></a>

```cpp
bool playToolkitTone(uint8_t tone, uint32_t duration)

```



- **Parameters**:
  - **tone** The tone to play.
  - **duration** The duration of the tone in milliseconds.
- **Return**: True if the operation was successful, false otherwise.

## Public Attributes Documentation

### variablestream
<a id="a1fedccb117956a95308725f08be5a892"></a>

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

### SIM card functions



#### functionsimUnlock
<a id="a466fae623fa90d89e3b899f8ad9b6770"></a>

```cpp
bool simUnlock(const char * pin)

```



- **Parameters**:
  - **pin** The PIN code to unlock the SIM card.
- **Return**: True if the SIM card was successfully unlocked, false otherwise

#### functiongetSimCCID
<a id="a8ba9e16bbba657b10ebb7da122c21d54"></a>

```cpp
String getSimCCID()

```



- **Return**: The SIM card&#x27;s CCID as a String.

#### functiongetIMEI
<a id="a27acb4e97886f54e2d741c5554a25aa4"></a>

```cpp
String getIMEI()

```



- **Return**: The modem&#x27;s IMEI as a String.

#### functiongetIMSI
<a id="a33c0b782e1076262c262063857d648a2"></a>

```cpp
String getIMSI()

```



- **Return**: The modem&#x27;s IMSI as a String.

#### functiongetSimStatus
<a id="a04fe0ca24dc592e8e564c9669fd4a314"></a>

```cpp
[SimStatus](../files/_tiny_gsm_g_p_r_s_8tpp.md#a88faf9e645594ddb7300d159bc0fe5e0) getSimStatus(uint32_t timeout_ms = 10000L)

```



- **Parameters**:
  - **timeout_ms** The timeout in milliseconds to wait for a response.
- **Return**: The SIM card status as a <a href="_tiny_gsm_g_p_r_s_8tpp.html#a88faf9e645594ddb7300d159bc0fe5e0" class="m-doc">SimStatus</a> enum value.

### GPRS functions



#### functiongprsConnect
<a id="a23ddc191f39cb31d183d91bc89b4bd44"></a>

```cpp
bool gprsConnect(const char * apn, const char * user = nullptr, const char * pwd = nullptr)

```



- **Parameters**:
  - **apn** The Access Point Name (APN) of the network.
  - **user** The username for the APN (optional).
  - **pwd** The password for the APN (optional).
- **Return**: True if the connection was successful, false otherwise.

#### functiongprsDisconnect
<a id="aa6decbde976ddbdee7e0d5a0047f46da"></a>

```cpp
bool gprsDisconnect()

```



- **Return**: True if the disconnection was successful, false otherwise.

#### functionisGprsConnected
<a id="a047ca5d9e0d99bcc87e5dbce11403aec"></a>

```cpp
bool isGprsConnected()

```



- **Return**: True if connected, false otherwise.

#### functiongetOperator
<a id="aa80d4559b92f4ab0d4a1142013364821"></a>

```cpp
String getOperator()

```



- **Return**: The current network operator as a String.

#### functiongetProvider
<a id="ab7e7f9a40980a4430c9320f307c0713d"></a>

```cpp
String getProvider()

```



- **Return**: The current network provider as a String.

### Socket listening functions



#### functionmaintain
<a id="a35e2f8d26fd77dd0c217631b153d41bc"></a>

```cpp
void maintain()

```



### Phone call functions



#### functioncallAnswer
<a id="a6b4a239a88045684c75450ba1fed7357"></a>

```cpp
bool callAnswer()

```



- **Return**: True if the call was answered successfully, false otherwise

#### functioncallNumber
<a id="ac37617522cec7757a026ff4afde827e2"></a>

```cpp
bool callNumber(const String & number)

```



- **Parameters**:
  - **number** The number to call
- **Return**: True if the call was made successfully, false otherwise

#### functioncallHangup
<a id="ad526aeba6fa6c5cadfc62bf0be261cb7"></a>

```cpp
bool callHangup()

```



- **Return**: True if the call was hung up successfully, false otherwise

#### functiondtmfSend
<a id="a8bcc2a98729f0c4fe2b4a67d1a1e3cfc"></a>

```cpp
bool dtmfSend(char cmd, int duration_ms = 100)

```



- **Parameters**:
  - **cmd** The command to send
  - **duration_ms** The tone duration
- **Return**: True if the DTMF message was sent successfully, false otherwise

### Text messaging (SMS) functions



#### functionsendUSSD
<a id="a0d0e6c715e06650381620ec1417edcfd"></a>

```cpp
String sendUSSD(const String & code)

```



- **Parameters**:
  - **code** The USSD code to send.
- **Return**: The response from the network as a String.

#### functionsendSMS
<a id="afbbd31f4c58b16319bef3e3b9e42b5dd"></a>

```cpp
bool sendSMS(const String & number, const String & text)

```



- **Parameters**:
  - **number** The recipient&#x27;s phone number.
  - **text** The message text.
- **Return**: True if the message was successfully sent, false otherwise.

#### functionsendSMS_UTF16
<a id="a430127e129d6fb41b643a0364deca94b"></a>

```cpp
bool sendSMS_UTF16(const char *const number, const void * text, size_t len)

```



- **Parameters**:
  - **number** The recipient&#x27;s phone number.
  - **text** The message text in UTF-16 encoding.
  - **len** The length of the message text.
- **Return**: True if the message was successfully sent, false otherwise.

### GSM location functions



#### functiongetGsmLocationRaw
<a id="af00b039ec514996fda8e509f84c48066"></a>

```cpp
String getGsmLocationRaw()

```



- **Return**: The raw GSM location data as a String.

#### functiongetGsmLocation
<a id="a58c3f3447ffd2b0971193c01cd3b249c"></a>

```cpp
String getGsmLocation()

```



- **Return**: The GSM location data as a String.

#### functiongetGsmLocationTime
<a id="ad75df6e99b6198fa36a881747526b86b"></a>

```cpp
bool getGsmLocationTime(int * year, int * month, int * day, int * hour, int * minute, int * second)

```



- **Parameters**:
  - **year** Pointer to store the year.
  - **month** Pointer to store the month.
  - **day** Pointer to store the day.
  - **hour** Pointer to store the hour.
  - **minute** Pointer to store the minute.
  - **second** Pointer to store the second.
- **Return**: True if the time was successfully retrieved, false otherwise.

### Time functions



#### functiongetGSMDateTime
<a id="adaaa4aba622ee5d874fcc2abc6109e84"></a>

```cpp
String getGSMDateTime([TinyGSMDateTimeFormat](../files/_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714) format)

```



- **Parameters**:
  - **format** The date or time part to get: <a href="_tiny_gsm_time_8tpp.html#a4d77a5e8d7107365e5ca6f8815ac5714a3a71049a0bde1d65e19880990e6a9b75" class="m-doc">TinyGSMDateTimeFormat::<wbr />DATE_FULL</a>, <a href="_tiny_gsm_time_8tpp.html#a4d77a5e8d7107365e5ca6f8815ac5714a43354b9116100a9ffc05d385bd6eb65a" class="m-doc">TinyGSMDateTimeFormat::<wbr />DATE_TIME</a>, or <a href="_tiny_gsm_time_8tpp.html#a4d77a5e8d7107365e5ca6f8815ac5714ab7b6a20afa4e115d7973ed731f60aa36" class="m-doc">TinyGSMDateTimeFormat::<wbr />DATE_DATE</a>
- **Return**: The date and/or time from the module

#### functiongetNetworkTime
<a id="a68d9baf6ba1f006441b3d71e5e058cdb"></a>

```cpp
bool getNetworkTime(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone)

```



- **Parameters**:
  - **year** Reference to an int for the year
  - **month** Reference to an int for the month
  - **day** Reference to an int for the day
  - **hour** Reference to an int for the hour
  - **minute** Reference to an int for the minute
  - **second** Reference to an int for the second
  - **timezone** Reference to a float for the timezone
- **Return**: True if the references have been filled with valid values from the GSM module, false otherwise.

#### functiongetNetworkUTCTime
<a id="ae8e03f2f8c124b8758383ac8c109bc9e"></a>

```cpp
bool getNetworkUTCTime(int * year, int * month, int * day, int * hour, int * minute, int * second, float * timezone)

```



- **Parameters**:
  - **year** Reference to an int for the year
  - **month** Reference to an int for the month
  - **day** Reference to an int for the day
  - **hour** Reference to an int for the hour
  - **minute** Reference to an int for the minute
  - **second** Reference to an int for the second
  - **timezone** Reference to a float for the timezone
- **Return**: True if the references have been filled with valid values from the GSM module, false otherwise.

#### functiongetNetworkEpoch
<a id="a96cf8b52cd88938c4211d17de826376e"></a>

```cpp
uint32_t getNetworkEpoch([TinyGSM_EpochStart](../files/_tiny_gsm_time_8tpp.md#a5addcc95a1822928505c18c8b9b9a277) epoch = <a href="_tiny_gsm_time_8tpp.html#a5addcc95a1822928505c18c8b9b9a277a15395d0642f86c5992abbca5e56e2b29" class="m-doc">TinyGSM_EpochStart::<wbr />UNIX</a>)

```



- **Parameters**:
  - **epoch** The epoch start to use.
- **Return**: The offset from the start of the epoch or 0 if the epoch could not be retrieved.

### NTP server functions



#### functionNTPServerSync
<a id="a72a863af36cd16f7f0211b1f1f5105e8"></a>

```cpp
bool NTPServerSync(const char * server = &quot;pool.ntp.org&quot;, int TimeZone = 0)

```



> [!TIP]
> In versions 0.12.0 and prior, this function returned a byte, the meaning of which varied by modem. In some cases the return value indicated success with 0 and failure with other codes. In the current version, it returns a boolean indicating success or failure.

- **Parameters**:
  - **server** The NTP server to use
  - **TimeZone** The timezone offset
- **Return**: True if the synchronization was successful, false otherwise.

#### functionwaitForTimeSync
<a id="a50d239cdcd408a6448ab1e5e1b24504a"></a>

```cpp
bool waitForTimeSync(uint16_t timeout_s = 120)

```



- **Parameters**:
  - **timeout_s** The timeout in seconds
- **Return**: True if the modem synchronized successfully, false otherwise.

### Battery functions



#### functiongetBattVoltage
<a id="af41311b4c55dea716a0ef6afd14846ac"></a>

```cpp
int16_t getBattVoltage()

```



> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the input voltage going to the module from your main processor board, not the battery voltage of your main processor.

- **Return**: The battery voltage measured by the modem module.

#### functiongetBattPercent
<a id="a349ded65e22bc04beb5dd320b58965d6"></a>

```cpp
int8_t getBattPercent()

```



> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the percent from the input voltage going to the module from your main processor board, not the battery percent of your main processor.

- **Return**: The current battery percent.

#### functiongetBattChargeState
<a id="ac2179871063de50df9e3134a049f68b0"></a>

```cpp
int8_t getBattChargeState()

```



- **Return**: The battery charge state.

#### functiongetBattStats
<a id="a0aeea9308d460dcd811089c5821eada3"></a>

```cpp
bool getBattStats(int8_t & chargeState, int8_t & percent, int16_t & milliVolts)

```



- **Parameters**:
  - **chargeState** A reference to an int to set to the battery charge state
  - **percent** A reference to an int to set to the battery percent
  - **milliVolts** A reference to an int to set to the battery voltage
- **Return**: True if the battery stats were updated by the module, false otherwise.

### GPS (GNSS, GLONASS) functions



#### functionenableGPS
<a id="a2e2ba379f9703e75cd9fcccbaa612b14"></a>

```cpp
bool enableGPS()

```



- **Return**: True if the GPS module was successfully enabled, false otherwise.

#### functiondisableGPS
<a id="a0a241f7bc6888f1f3029bf05a3eb7447"></a>

```cpp
bool disableGPS()

```



- **Return**: True if the GPS module was successfully disabled, false otherwise.

#### functiongetGPSraw
<a id="a72ee31b48c9c88b9e58e0990a49fc070"></a>

```cpp
String getGPSraw()

```



- **Return**: The raw GPS data string.

#### functiongetGPS
<a id="a74e228fb9ee58595c6d009a1cc1ed299"></a>

```cpp
bool getGPS(float * lat, float * lon, float * speed = 0, float * alt = 0, int * vsat = 0, int * usat = 0, float * accuracy = 0, int * year = 0, int * month = 0, int * day = 0, int * hour = 0, int * minute = 0, int * second = 0)

```



- **Parameters**:
  - **lat** Pointer to store the latitude.
  - **lon** Pointer to store the longitude.
  - **speed** Pointer to store the speed (optional).
  - **alt** Pointer to store the altitude (optional).
  - **vsat** Pointer to store the number of visible satellites (optional).
  - **usat** Pointer to store the number of used satellites (optional).
  - **accuracy** Pointer to store the accuracy (optional).
  - **year** Pointer to store the year (optional).
  - **month** Pointer to store the month (optional).
  - **day** Pointer to store the day (optional).
  - **hour** Pointer to store the hour (optional).
  - **minute** Pointer to store the minute (optional).
  - **second** Pointer to store the second (optional).
- **Return**: True if the GPS data was successfully retrieved, false otherwise.

#### functiongetGPSTime
<a id="a80b8c15b45600f4ea898ed3a6050c0d4"></a>

```cpp
bool getGPSTime(int * year, int * month, int * day, int * hour, int * minute, int * second)

```



- **Parameters**:
  - **year** Pointer to store the year.
  - **month** Pointer to store the month.
  - **day** Pointer to store the day.
  - **hour** Pointer to store the hour.
  - **minute** Pointer to store the minute.
  - **second** Pointer to store the second.
- **Return**: True if the GPS time data was successfully retrieved, false otherwise.

#### functionsetGNSSMode
<a id="a06c014af9726e678f7ca075a7861b840"></a>

```cpp
String setGNSSMode(uint8_t mode, bool dpo)

```



- **Parameters**:
  - **mode** The GNSS mode to set.
  - **dpo** Whether to enable or disable DPO.
- **Return**: The result of the operation.

#### functiongetGNSSMode
<a id="a4890bbf0e624e696509d5fb196d50b3a"></a>

```cpp
uint8_t getGNSSMode()

```



- **Return**: The current GNSS mode.

### Bluetooth functions



#### functionenableBluetooth
<a id="a495ebed12f0fd5cda6c42190ee61d815"></a>

```cpp
bool enableBluetooth()

```



- **Return**: True if the Bluetooth was successfully enabled, false otherwise.

#### functiondisableBluetooth
<a id="add9a2820b23a6170fbf4e6e42b85f4b7"></a>

```cpp
bool disableBluetooth()

```



- **Return**: True if the Bluetooth was successfully disabled, false otherwise.

#### functionsetBluetoothVisibility
<a id="a38291783d84cf0f8eee11d07d147fd79"></a>

```cpp
bool setBluetoothVisibility(bool visible)

```



- **Parameters**:
  - **visible** True to make the modem visible over Bluetooth, false to make it invisible.
- **Return**: True if the Bluetooth visibility was successfully changed, false otherwise.

#### functionsetBluetoothHostName
<a id="a0be1bed0865059ee233c7aba5ea5073f"></a>

```cpp
bool setBluetoothHostName(const char * name)

```



- **Parameters**:
  - **name** The name visible to other Bluetooth objects
- **Return**: True if the Bluetooth host name was successfully changed, false otherwise.

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
