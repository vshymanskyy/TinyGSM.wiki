---
title: TinyGsmXBee
---

# TinyGsmXBee (class)

**Module:** **[TinyGsmXBee](class_tiny_gsm_x_bee.html)** **/**

Class for the Digi XBee family of modems.

`#include <src/TinyGsmClientXBee.h>`

Inherits from TinyGsmModem&lt;TinyGsmXBee, TinyGsmXBeeModemConfig&gt;, TinyGsmGPRS&lt;TinyGsmXBee&gt;, TinyGsmWifi&lt;TinyGsmXBee&gt;, TinyGsmTCP&lt;TinyGsmXBee, TinyGsmXBeeTcpConfig&gt;, TinyGsmSMS&lt;TinyGsmXBee&gt;, TinyGsmBattery&lt;TinyGsmXBee&gt;, TinyGsmTemperature&lt;TinyGsmXBee&gt;, 

## Public Types

|                | Name           |
| -------------- | -------------- |
| class | GsmClientXBee <br>Inner client. |
| class | TinyGsmXBee::GsmClientSecureXBee <br>Inner secure client. |
| typedef  | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) <br> |

## Basic functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[begin](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)**( pin = nullptr, ) <br>Sets up the GSM module. |
|  | **[init](class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)**( pin = nullptr, ) <br>Sets up the GSM module. |
|  | **[sendAT](class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)**( cmd = , ) <br>Recursive variadic template to send AT commands. |
|  | **[setBaud](class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)**( baud = , ) <br>Set the module baud rate. |
|  | **[setDefaultBaud](class_tiny_gsm_modem.md#ac0a4b1d359f20a7bf54667858141b591)**( baud = , ) <br>Set the default baud rate for the modem, ie, the baud rate that the modem will use after a reset or power cycle. |
|  | **[forceModemBaud](class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)**( at_serial = ,  targetBaud = , ) <br>Attempt to set the modem baud rate by trying set the command to change the baud rate to various common baud rates and seeing if the modem responds to AT commands at that baud rate. |
|  | **[testAT](class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)**( timeout_ms = 10000L, ) <br>Test response to AT commands. |
|  | **[waitResponse](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)**( timeout_ms = ,  data = ,  r1 = <a href="struct_tiny_gsm_x_bee_modem_config.html#acf5b52d6b960e96077f239e940a1fa69" class="m-doc">ModemConfig::<wbr />GSM_OK</a>,  r2 = <a href="struct_tiny_gsm_x_bee_modem_config.html#a37e3eeea0e47ac734d764f3edea70907" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>,  r3 = nullptr,  r4 = nullptr,  r5 = nullptr,  r6 = nullptr,  r7 = nullptr,  r8 = nullptr, ) <br>Listen for responses to commands and handle URCs. |
|  | **[getConfiguredModem](class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)**() <br>Gets the configured modem manufacture and model based on the compile-time traits. |
|  | **[getModemInfo](class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)**() <br>Asks for modem information via the 3GPP TS 27.007 standard ATI command. |
|  | **[getModemName](class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)**() <br>Get the modem name - a combination of the manufacturer and model, as the modem calls itself. |
|  | **[getModemManufacturer](class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)**() <br>Get the modem manufacturer. |
|  | **[getModemModel](class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)**() <br>Get the modem model. |
|  | **[getModemRevision](class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)**() <br>Get the modem revision information. |
|  | **[getModemSerialNumber](class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)**() <br>Get the modem serial number. |
|  | **[factoryDefault](class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)**() <br>Reset the module to factory defaults. |

## Power functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[restart](class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)**( pin = nullptr, ) <br>Restart the module. |
|  | **[poweroff](class_tiny_gsm_modem.md#ab46d127fe8c4352aa21925e429c799d0)**() <br>Power off the module. |
|  | **[powerOff](class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)**() <br>Power off the module. |
|  | **[radioOff](class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)**() <br>Turn off the module radio. |
|  | **[sleepEnable](class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)**( enable = true, ) <br>Enable sleep on the module. |
|  | **[setPhoneFunctionality](class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)**( fun = ,  reset = false, ) <br>Set the phone functionality. |

## Generic network functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[getRegistrationStatus](class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)**() <br>Get the modem registration status on the network. |
|  | **[isNetworkConnected](class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)**() <br>Confirm whether the module is currently connected to the GSM/GPRS/LTE network. |
|  | **[waitForNetwork](class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)**( timeout_ms = 60000L,  check_signal = false, ) <br>Wait until the module has connected to the network. |
|  | **[getSignalQuality](class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)**() <br>Get the signal quality report. |
|  | **[getLocalIP](class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)**() <br>Get the Local IP address assigned to the module by the network as a String. |
|  | **[localIP](class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)**() <br>Get the Local IP address assigned to the module by the network as an IPAddress object. |

## Utilities



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[streamWrite](class_tiny_gsm_modem.md#aa03b38efd4eb8437c9e5ed92aac89742)**( last = , ) <br>Write a value to the modem stream. |
|  | **[streamDump](class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)**( expected_len = , ) <br>Dump the modem stream, completely discarding any data in it without attempting to parse any URC&#x27;s in it. |

## SIM card functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[simUnlock](class_tiny_gsm_g_p_r_s.md#a466fae623fa90d89e3b899f8ad9b6770)**( pin = , ) <br>Unlock the SIM card with a PIN code. |
|  | **[getSimCCID](class_tiny_gsm_g_p_r_s.md#a8ba9e16bbba657b10ebb7da122c21d54)**() <br>Get the SIM card&#x27;s CCID via AT+CCID. |
|  | **[getIMEI](class_tiny_gsm_g_p_r_s.md#a27acb4e97886f54e2d741c5554a25aa4)**() <br>Get the modem&#x27;s TA Serial Number Identification (IMEI) via AT+GSN. |
|  | **[getIMSI](class_tiny_gsm_g_p_r_s.md#a33c0b782e1076262c262063857d648a2)**() <br>Get the modem&#x27;s International Mobile Subscriber Identity (IMSI) via AT+CIMI. |
|  | **[getSimStatus](class_tiny_gsm_g_p_r_s.md#a04fe0ca24dc592e8e564c9669fd4a314)**( timeout_ms = 10000L, ) <br>Get the SIM card status. |

## GPRS functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[gprsConnect](class_tiny_gsm_g_p_r_s.md#a23ddc191f39cb31d183d91bc89b4bd44)**( apn = ,  user = nullptr,  pwd = nullptr, ) <br>Connect to a GPRS network. |
|  | **[gprsDisconnect](class_tiny_gsm_g_p_r_s.md#aa6decbde976ddbdee7e0d5a0047f46da)**() <br>Disconnect from the GPRS network. |
|  | **[isGprsConnected](class_tiny_gsm_g_p_r_s.md#a047ca5d9e0d99bcc87e5dbce11403aec)**() <br>Check if currently attached to GPRS/EPS service. |
|  | **[getOperator](class_tiny_gsm_g_p_r_s.md#aa80d4559b92f4ab0d4a1142013364821)**() <br>Get the current network operator. |
|  | **[getProvider](class_tiny_gsm_g_p_r_s.md#ab7e7f9a40980a4430c9320f307c0713d)**() <br>Get the current network provider. |

## WiFi functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[networkConnect](class_tiny_gsm_wifi.md#afdbf9f1bbd066ebfe1733b65f1bd6571)**( ssid = ,  pwd = , ) <br>Connect to a WiFi network. |
|  | **[networkDisconnect](class_tiny_gsm_wifi.md#ad361ae16422d411d86dec9964678cb87)**() <br>Disconnect from the WiFi network. |

## Socket listening functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[maintain](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)**() <br>Maintain the modem connection and check for incoming data. |

## Text messaging (SMS) functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[sendUSSD](class_tiny_gsm_s_m_s.md#a0d0e6c715e06650381620ec1417edcfd)**( code = , ) <br>Send a USSD code to the network. |
|  | **[sendSMS](class_tiny_gsm_s_m_s.md#afbbd31f4c58b16319bef3e3b9e42b5dd)**( number = ,  text = , ) <br>Send an SMS message. |
|  | **[sendSMS_UTF16](class_tiny_gsm_s_m_s.md#a430127e129d6fb41b643a0364deca94b)**( number = ,  text = ,  len = , ) <br>Send an SMS message in UTF-16 encoding. |

## Battery functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[getBattVoltage](class_tiny_gsm_battery.md#af41311b4c55dea716a0ef6afd14846ac)**() <br>Get the current battery voltage. |
|  | **[getBattPercent](class_tiny_gsm_battery.md#a349ded65e22bc04beb5dd320b58965d6)**() <br>Get the current battery percent. |
|  | **[getBattChargeState](class_tiny_gsm_battery.md#ac2179871063de50df9e3134a049f68b0)**() <br>Get the battery charging state. |
|  | **[getBattStats](class_tiny_gsm_battery.md#a0aeea9308d460dcd811089c5821eada3)**( chargeState = ,  percent = ,  milliVolts = , ) <br>Get the all battery state. |

## Temperature functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[getTemperature](class_tiny_gsm_temperature.md#aab76cfbab3183877b3fa4f005cdbc394)**() <br>Get the modem chip temperature in degrees celsius. |

## Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[getBeeName](#a519acaa082e5b73d739b976b6b14951f)**() <br>Get the name of the XBee module currently in use. |
|  | **[getSeries](#a17f45d972ac52cc7f3c90ae55b8cdbbf)**(  = , ) <br>Get the series of the XBee module and store it internally. |
|  | **[streamClear](#a82712d01327655c859088ce9147efece)**(  = , ) <br>Clear out the stream buffer. |
|  | **[commandMode](#a009aac7c3a3b70e7f6ad74af8c911e48)**( retries = 5, ) <br>Put the XBee into command mode. |
|  | **[writeChanges](#a6ccd761ccaebb0cf914de9ca663a8d26)**(  = , ) <br>Write changes to flash and apply them. |
|  | **[exitCommand](#a66ff7236862d153d277452fc37a43a27)**(  = , ) <br>Exit command mode. |
|  | **[exitAndFail](#acd411093a44157682339ba225fb19e28)**(  = , ) <br>Exit command mode and return false. |
|  | **[readResponseString](#ac8e6a48b1769315e815b2fc6b123c890)**( timeout_ms = 1000, ) <br>Reads a response from the XBee module as a string, waiting up to timeout_ms milliseconds for data to become available. |
|  | **[readResponseInt](#a27e23fb45f33680b66b188dc47a9a355)**( timeout = 1000L, ) <br>Reads a response from the XBee module as an integer, waiting up to timeout milliseconds for data to become available. |
|  | **[sendATGetString](#adc63f167bef2ee9a27173899b322978a)**( cmd = , ) <br>Send an AT command to the XBee module and read the response as a string. |
|  | **[changeSettingIfNeeded](#a623d62e3cd13c71fbf87476836aa0166)**( cmd = ,  newValue = ,  timeout_ms = 1000L, ) <br>Sends an AT command to the XBee module and changes the setting if needed. |
|  | **[changeSettingIfNeeded](#a236f56458072ad8fb93101778011482e)**( cmd = ,  newValue = ,  timeout_ms = 1000L, ) <br>Sends an AT command to the XBee module and changes the setting if needed. |
|  | **[gotIPforSavedHost](#a4c28681485897ab2e1c352d2b299e1e4)**() <br>Verifies if the saved host has a valid IP address. |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
|  | **[stream](#ae155cf43285c030d142fa1c7e7648f81)** <br>Stream used to communicate with the modem. |

## Public Types Documentation

### classGsmClientXBee


### classTinyGsmXBee::GsmClientSecureXBee


### typedefregStatusType
<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>

```cpp
;
```



## Public Functions Documentation

### functiongetBeeName
<a id="a519acaa082e5b73d739b976b6b14951f"></a>

```cpp
 getBeeName()
```



- **Return**: The name of the current XBee module.

### functiongetSeries
<a id="a17f45d972ac52cc7f3c90ae55b8cdbbf"></a>

```cpp
 getSeries(  = , )
```



### functionstreamClear
<a id="a82712d01327655c859088ce9147efece"></a>

```cpp
 streamClear(  = , )
```



### functioncommandMode
<a id="a009aac7c3a3b70e7f6ad74af8c911e48"></a>

```cpp
 commandMode( retries = 5, )
```


If it is already in command mode, this function will return true. If it is not in command mode, it will attempt to enter command mode.

- **Parameters**:
  - **retries** The number of times to retry entering command mode.
- **Return**: True if the XBee is in command mode, false otherwise.

### functionwriteChanges
<a id="a6ccd761ccaebb0cf914de9ca663a8d26"></a>

```cpp
 writeChanges(  = , )
```



- **Return**: True if the changes were written and applied successfully, false otherwise.

### functionexitCommand
<a id="a66ff7236862d153d277452fc37a43a27"></a>

```cpp
 exitCommand(  = , )
```



### functionexitAndFail
<a id="acd411093a44157682339ba225fb19e28"></a>

```cpp
 exitAndFail(  = , )
```


This is a convenience function for use in functions that need to exit command mode and return false on failure.

- **Return**: False, always.

### functionreadResponseString
<a id="ac8e6a48b1769315e815b2fc6b123c890"></a>

```cpp
 readResponseString( timeout_ms = 1000, )
```



- **Parameters**:
  - **timeout_ms** The maximum time to wait for a response, in milliseconds.
- **Return**: The response from the XBee module as a string.

### functionreadResponseInt
<a id="a27e23fb45f33680b66b188dc47a9a355"></a>

```cpp
 readResponseInt( timeout = 1000L, )
```



- **Parameters**:
  - **timeout** The maximum time to wait for a response, in milliseconds.
- **Return**: The response from the XBee module as an integer.

### functionsendATGetString
<a id="adc63f167bef2ee9a27173899b322978a"></a>

```cpp
 sendATGetString( cmd = , )
```



- **Parameters**:
  - **cmd** The AT command to send.
- **Return**: The response from the XBee module as a string.

### functionchangeSettingIfNeeded
<a id="a623d62e3cd13c71fbf87476836aa0166"></a>

```cpp
 changeSettingIfNeeded( cmd = ,  newValue = ,  timeout_ms = 1000L, )
```



- **Parameters**:
  - **cmd** The AT command to send.
  - **newValue** The new value to set.
  - **timeout_ms** The maximum time to wait for a response, in milliseconds.
- **Return**: True if the setting was changed successfully, false otherwise.

### functionchangeSettingIfNeeded
<a id="a236f56458072ad8fb93101778011482e"></a>

```cpp
 changeSettingIfNeeded( cmd = ,  newValue = ,  timeout_ms = 1000L, )
```



- **Parameters**:
  - **cmd** The AT command to send.
  - **newValue** The new value to set.
  - **timeout_ms** The maximum time to wait for a response, in milliseconds.
- **Return**: True if the setting was changed successfully, false otherwise.

### functiongotIPforSavedHost
<a id="a4c28681485897ab2e1c352d2b299e1e4"></a>

```cpp
 gotIPforSavedHost()
```



- **Return**: True if the saved host has a valid IP address, false otherwise.

## Public Attributes Documentation

### variablestream
<a id="ae155cf43285c030d142fa1c7e7648f81"></a>

```cpp
 stream;
```



## Public Functions Documentation

### Basic functions



#### functionbegin
<a id="ae4397a65939a770e478e29c718d13e59"></a>

```cpp
 begin( pin = nullptr, )
```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### functioninit
<a id="a27f7f71fb1a2008dc57f6d454564022c"></a>

```cpp
 init( pin = nullptr, )
```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was set up as expected, false otherwise.

#### functionsendAT
<a id="afa190e606feb7831c86094577064d2e6"></a>

```cpp
 sendAT( cmd = , )
```



- **Parameters**:
  - **cmd** The commands to send

#### functionsetBaud
<a id="a279bffb4e905f1150dadab726e8482f2"></a>

```cpp
 setBaud( baud = , )
```





> [!NOTE]
> After setting and applying the new baud rate, you will have to end() and begin() the serial object.

- **Parameters**:
  - **baud** The baud rate to use
- **Return**: True if the baud rate was set successfully, false otherwise.

#### functionsetDefaultBaud
<a id="ac0a4b1d359f20a7bf54667858141b591"></a>

```cpp
 setDefaultBaud( baud = , )
```



- **Parameters**:
  - **baud** The baud rate to set the modem to use after a reset or power cycle.
- **Return**: True if the command was successful, false otherwise.

#### functionforceModemBaud
<a id="a0ff68001b77fed375db7e048bc5ab5f4"></a>

```cpp
 forceModemBaud( at_serial = ,  targetBaud = , )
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
 testAT( timeout_ms = 10000L, )
```



- **Parameters**:
  - **timeout_ms** the amount of time to test for; optional with a default value of 10s.
- **Return**: True if the module responded to AT commands, false otherwise.

#### functionwaitResponse
<a id="a4416426fc61492fcb761139b85f1535b"></a>

```cpp
 waitResponse( timeout_ms = ,  data = ,  r1 = <a href="struct_tiny_gsm_x_bee_modem_config.html#acf5b52d6b960e96077f239e940a1fa69" class="m-doc">ModemConfig::<wbr />GSM_OK</a>,  r2 = <a href="struct_tiny_gsm_x_bee_modem_config.html#a37e3eeea0e47ac734d764f3edea70907" class="m-doc">ModemConfig::<wbr />GSM_ERROR</a>,  r3 = nullptr,  r4 = nullptr,  r5 = nullptr,  r6 = nullptr,  r7 = nullptr,  r8 = nullptr, )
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
 getConfiguredModem()
```



> [!TIP]
> This does **not** query the modem for its actual manufacture and model, but rather returns the values that were set at compile time.

- **Return**: The configured modem manufacture and model based on the compile-time traits.

#### functiongetModemInfo
<a id="a587c942eefa8b4905da4cfaf79d04c53"></a>

```cpp
 getModemInfo()
```



> [!NOTE]
> The actual value and style of the response is quite varied

- **Return**: Some info about the GSM module.

#### functiongetModemName
<a id="a500246b8d736f654ffd91db17664e42a"></a>

```cpp
 getModemName()
```



- **Return**: The modem name

#### functiongetModemManufacturer
<a id="a3bf0eb3d18cefc70a0277103719873aa"></a>

```cpp
 getModemManufacturer()
```



- **Return**: The modem manufacturer

#### functiongetModemModel
<a id="ae0ca787c0bb16776f3b326a899c39d4e"></a>

```cpp
 getModemModel()
```



- **Return**: The modem model, as it calls itself

#### functiongetModemRevision
<a id="a748dce8b32f1a5d4ca0f9bf9a5ea55a2"></a>

```cpp
 getModemRevision()
```


What is returned as the revision may be either a hardware or a firmware version or some combination of both.

- **Return**: The modem revision information

#### functiongetModemSerialNumber
<a id="a3a13f308ec6beb7e2a270d1ece67978e"></a>

```cpp
 getModemSerialNumber()
```


This is usually equivalent to the IMEI for cellular modems and the MAC address for WiFi modems.

- **Return**: The modem serial number

#### functionfactoryDefault
<a id="a229a18e6a1226a51301ba3a41f75947d"></a>

```cpp
 factoryDefault()
```


This generally restarts the module as well.

- **Return**: True if the module successfully reset to default, false otherwise.

### Power functions



#### functionrestart
<a id="a986567555e19bc82fc3f4f154f89de40"></a>

```cpp
 restart( pin = nullptr, )
```



- **Parameters**:
  - **pin** A pin code to unlock the SIM, if necessary
- **Return**: True if the module was successfully restarted, false otherwise.

#### functionpoweroff
<a id="ab46d127fe8c4352aa21925e429c799d0"></a>

```cpp
 poweroff()
```



**Deprecated**: [deprecated](deprecated.html#_deprecated000001)

- **Deprecated**:
deprecated
- **Return**: True if the module was successfully powered down, false otherwise.

#### functionpowerOff
<a id="ac6d0ce36377992e00b0d38c5cb1a9126"></a>

```cpp
 powerOff()
```



- **Return**: True if the module was successfully powered down, false otherwise.

#### functionradioOff
<a id="a084efec47f33f71933c2084bf4c3fead"></a>

```cpp
 radioOff()
```



- **Return**: True if the module radio was successfully turned off, false otherwise.

#### functionsleepEnable
<a id="ae293a3c9ef0c55ce7dbc05a29dd5c3a7"></a>

```cpp
 sleepEnable( enable = true, )
```


For some modules this immediately puts the module to sleep, for others this sets them to be able to sleep based on pin levels.

- **Parameters**:
  - **enable** True to enable sleep, false to disable
- **Return**: True if sleep was successfully enabled or disabled, false otherwise.

#### functionsetPhoneFunctionality
<a id="a496f2e6fb026bea432f2f3d31b50d2be"></a>

```cpp
 setPhoneFunctionality( fun = ,  reset = false, )
```



- **Parameters**:
  - **fun** The phone functionality setting. The value and meaning of this varies by module; check your documentation.
  - **reset** True to reset the module before changing the functionality.
- **Return**: True if the phone functionality was successfully changed, false otherwise.

### Generic network functions



#### functiongetRegistrationStatus
<a id="a75286fdda3bb1672f1c88a06d010c04d"></a>

```cpp
 getRegistrationStatus()
```



- **Return**: The modem-specific registration status value.

#### functionisNetworkConnected
<a id="ac6923f6667d67ec47e88a15d34d365fe"></a>

```cpp
 isNetworkConnected()
```



- **Return**: True if the module is connected to the network, false otherwise.

#### functionwaitForNetwork
<a id="a8cdad3a71c520124dd1d5aed16ee726b"></a>

```cpp
 waitForNetwork( timeout_ms = 60000L,  check_signal = false, )
```



- **Parameters**:
  - **timeout_ms** The time to wait for attachment in milliseconds. Optional with a default value of 1 minute.
  - **check_signal** True to alternate between checking for connection and checking the signal strength.
- **Return**: True if the module is now connected to the network, false otherwise.

#### functiongetSignalQuality
<a id="a714c21a155a823bb32a7be87fde815bd"></a>

```cpp
 getSignalQuality()
```


This is often a "CSQ" value ranging from 0 to 32, but may be an RSSI or a percent.

- **Return**: The signal quality

#### functiongetLocalIP
<a id="a69cbe284005cf8831b0155f5ba721d87"></a>

```cpp
 getLocalIP()
```



- **Return**: The local IP address

#### functionlocalIP
<a id="ab6aae9d6513ea9496f79704367eeff44"></a>

```cpp
 localIP()
```



- **Return**: The local IP address

### Utilities



#### functionstreamWrite
<a id="aa03b38efd4eb8437c9e5ed92aac89742"></a>

```cpp
 streamWrite( last = , )
```



- **Parameters**:
  - **last** The value to write.

#### functionstreamDump
<a id="a20ccc061bab4e038a8800c244e761ecd"></a>

```cpp
 streamDump( expected_len = , )
```


This is good for discarding an expected number of characters from the stream without waiting a full timeout for each character.


**Todo**: [todo](todo.html#_todo000023)

- **Parameters**:
  - **expected_len** The number of characters to discard from the stream.

### SIM card functions



#### functionsimUnlock
<a id="a466fae623fa90d89e3b899f8ad9b6770"></a>

```cpp
 simUnlock( pin = , )
```



- **Parameters**:
  - **pin** The PIN code to unlock the SIM card.
- **Return**: True if the SIM card was successfully unlocked, false otherwise

#### functiongetSimCCID
<a id="a8ba9e16bbba657b10ebb7da122c21d54"></a>

```cpp
 getSimCCID()
```



- **Return**: The SIM card&#x27;s CCID as a String.

#### functiongetIMEI
<a id="a27acb4e97886f54e2d741c5554a25aa4"></a>

```cpp
 getIMEI()
```



- **Return**: The modem&#x27;s IMEI as a String.

#### functiongetIMSI
<a id="a33c0b782e1076262c262063857d648a2"></a>

```cpp
 getIMSI()
```



- **Return**: The modem&#x27;s IMSI as a String.

#### functiongetSimStatus
<a id="a04fe0ca24dc592e8e564c9669fd4a314"></a>

```cpp
 getSimStatus( timeout_ms = 10000L, )
```



- **Parameters**:
  - **timeout_ms** The timeout in milliseconds to wait for a response.
- **Return**: The SIM card status as a <a href="_tiny_gsm_g_p_r_s_8tpp.html#a88faf9e645594ddb7300d159bc0fe5e0" class="m-doc">SimStatus</a> enum value.

### GPRS functions



#### functiongprsConnect
<a id="a23ddc191f39cb31d183d91bc89b4bd44"></a>

```cpp
 gprsConnect( apn = ,  user = nullptr,  pwd = nullptr, )
```



- **Parameters**:
  - **apn** The Access Point Name (APN) of the network.
  - **user** The username for the APN (optional).
  - **pwd** The password for the APN (optional).
- **Return**: True if the connection was successful, false otherwise.

#### functiongprsDisconnect
<a id="aa6decbde976ddbdee7e0d5a0047f46da"></a>

```cpp
 gprsDisconnect()
```



- **Return**: True if the disconnection was successful, false otherwise.

#### functionisGprsConnected
<a id="a047ca5d9e0d99bcc87e5dbce11403aec"></a>

```cpp
 isGprsConnected()
```



- **Return**: True if connected, false otherwise.

#### functiongetOperator
<a id="aa80d4559b92f4ab0d4a1142013364821"></a>

```cpp
 getOperator()
```



- **Return**: The current network operator as a String.

#### functiongetProvider
<a id="ab7e7f9a40980a4430c9320f307c0713d"></a>

```cpp
 getProvider()
```



- **Return**: The current network provider as a String.

### WiFi functions



#### functionnetworkConnect
<a id="afdbf9f1bbd066ebfe1733b65f1bd6571"></a>

```cpp
 networkConnect( ssid = ,  pwd = , )
```



- **Parameters**:
  - **ssid** The SSID of the WiFi network
  - **pwd** The password of the WiFi network
- **Return**: True if successfully connected to the WiFi network, false otherwise.

#### functionnetworkDisconnect
<a id="ad361ae16422d411d86dec9964678cb87"></a>

```cpp
 networkDisconnect()
```



- **Return**: True if successfully disconnected from the WiFi network, false otherwise.

### Socket listening functions



#### functionmaintain
<a id="a35e2f8d26fd77dd0c217631b153d41bc"></a>

```cpp
 maintain()
```



### Text messaging (SMS) functions



#### functionsendUSSD
<a id="a0d0e6c715e06650381620ec1417edcfd"></a>

```cpp
 sendUSSD( code = , )
```



- **Parameters**:
  - **code** The USSD code to send.
- **Return**: The response from the network as a String.

#### functionsendSMS
<a id="afbbd31f4c58b16319bef3e3b9e42b5dd"></a>

```cpp
 sendSMS( number = ,  text = , )
```



- **Parameters**:
  - **number** The recipient&#x27;s phone number.
  - **text** The message text.
- **Return**: True if the message was successfully sent, false otherwise.

#### functionsendSMS_UTF16
<a id="a430127e129d6fb41b643a0364deca94b"></a>

```cpp
 sendSMS_UTF16( number = ,  text = ,  len = , )
```



- **Parameters**:
  - **number** The recipient&#x27;s phone number.
  - **text** The message text in UTF-16 encoding.
  - **len** The length of the message text.
- **Return**: True if the message was successfully sent, false otherwise.

### Battery functions



#### functiongetBattVoltage
<a id="af41311b4c55dea716a0ef6afd14846ac"></a>

```cpp
 getBattVoltage()
```



> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the input voltage going to the module from your main processor board, not the battery voltage of your main processor.

- **Return**: The battery voltage measured by the modem module.

#### functiongetBattPercent
<a id="a349ded65e22bc04beb5dd320b58965d6"></a>

```cpp
 getBattPercent()
```



> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the percent from the input voltage going to the module from your main processor board, not the battery percent of your main processor.

- **Return**: The current battery percent.

#### functiongetBattChargeState
<a id="ac2179871063de50df9e3134a049f68b0"></a>

```cpp
 getBattChargeState()
```



- **Return**: The battery charge state.

#### functiongetBattStats
<a id="a0aeea9308d460dcd811089c5821eada3"></a>

```cpp
 getBattStats( chargeState = ,  percent = ,  milliVolts = , )
```



- **Parameters**:
  - **chargeState** A reference to an int to set to the battery charge state
  - **percent** A reference to an int to set to the battery percent
  - **milliVolts** A reference to an int to set to the battery voltage
- **Return**: True if the battery stats were updated by the module, false otherwise.

### Temperature functions



#### functiongetTemperature
<a id="aab76cfbab3183877b3fa4f005cdbc394"></a>

```cpp
 getTemperature()
```



- **Return**: The modem chip temperature in degrees celsius.

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
