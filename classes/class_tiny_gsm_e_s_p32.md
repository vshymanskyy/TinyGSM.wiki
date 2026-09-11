---
title: TinyGsmESP32
---

# TinyGsmESP32 (class)

**Module:** **[TinyGsmESP32](class_tiny_gsm_e_s_p32.html)**

Class for the Espressif ESP32 modem, which is a Wi-Fi module with SSL support.



> [!WARNING]
> This class is used to communicate with a module that has been programmed with the AT command firmware.

`#include <src/TinyGsmClientESP32.h>`

Inherits from TinyGsmEspressif&lt;TinyGsmESP32, TinyGsmESP32ModemConfig&gt;, TinyGsmTCP&lt;TinyGsmESP32, TinyGsmESP32TcpConfig&gt;, TinyGsmSSL&lt;TinyGsmESP32&gt;, TinyGsmTime&lt;TinyGsmESP32&gt;, TinyGsmNTP&lt;TinyGsmESP32&gt;

## Public Types

|                | Name           |
| -------------- | -------------- |
| class | GsmClientESP32 <br>Inner client. |
| class | TinyGsmESP32::GsmClientSecureESP32 <br>Inner secure client. |
| typedef typename [ModemConfig::RegStatus](../modules/group__espressif__esp32.md#gad66900239d14bfe89e92613a9c678db9) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |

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

## Secure socket layer (SSL) certificate management functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[loadCertificate](class_tiny_gsm_s_s_l.md#a37576ebb1da4957d50bfdb00d7bfb5d4)**(const char * certificateName, const char * cert, const uint16_t len) <br>Load a new certificate onto the module. |
| bool | **[deleteCertificate](class_tiny_gsm_s_s_l.md#ae5c88e14a3e8705f6f3539b134158bb5)**(const char * filename) <br>Delete a certificate by name from the module&#x27;s filesystem. |
| bool | **[printCertificate](class_tiny_gsm_s_s_l.md#a3d084d7193a77544042f263ea44d0153)**(const char * filename, Stream & print_stream) <br>Print the contents of a certificate file to a stream. |
| bool | **[convertCertificate](class_tiny_gsm_s_s_l.md#ac424ebd0ca5eec2fe28b0cc20063f059)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char * filename) <br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCACertificate](class_tiny_gsm_s_s_l.md#a29a6ab204f3b19dab26a859590808e8f)**(const char * ca_cert_name) <br>Convert a certificate authority (CA) certificate. |
| bool | **[convertClientCertificates](class_tiny_gsm_s_s_l.md#ac88c474323560ed3772a6486dad3b2fa)**(const char * client_cert_name, const char * client_cert_key) <br>Convert a client certificate and its corresponding key. |
| bool | **[convertPSKandID](class_tiny_gsm_s_s_l.md#a5feec123351eb37fcad6c69c872f4d8c)**(const char * psk, const char * pskIdent) <br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKTable](class_tiny_gsm_s_s_l.md#afd308f593e5bea36e102f005e87971e5)**(const char * psk_table_name) <br>Convert a pre-shared key (PSK) table file. |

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

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[loadCACert](#a1f0c00b54c4de4373c8bde18a68ceb26)**(uint8_t certNumber, const char * cert, const uint16_t len) <br>Load a CA certificate into the modem&#x27;s flash memory for SSL connections. |
| bool | **[loadClientCert](#aa11bae43440dd1a66a8b3e66be7299d1)**(uint8_t certNumber, const char * cert, const uint16_t len) <br>Load a client certificate into the modem&#x27;s flash memory for SSL connections. |
| bool | **[loadPrivateKey](#ae7604633676f19a5df62baf2a499576a)**(uint8_t keyNumber, const char * key, const uint16_t len) <br>Load a private key into the modem&#x27;s flash memory for SSL connections. |
| bool | **[loadCertificateByNumber](#a0de17e68be2535e0f44260b9c9a6cefa)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, const char * cert, const uint16_t len) <br>Load a certificate into the modem&#x27;s flash memory for SSL connections by its number. |
| bool | **[deleteCertificateByNumber](#aa8351b04e2bd1e90a71f49ebc9f2b469)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber) <br>Delete a certificate from the modem&#x27;s flash memory for SSL connections by its number. |
| bool | **[printCertificateByNumber](#a9592eb4dfee250d6d8feb7b59d422136)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, Stream & print_stream) <br>Print a certificate from the modem&#x27;s flash memory for SSL connections by its number to a stream. |
| void | **[setTimeZone](#a175beb3d365396e994c5941c44ab1a7d)**(int8_t timezone, bool enable_sync = true) <br>Set the time zone for the modem and optionally enable SNTP time synchronization. |
| void | **[setTimeSyncInterval](#ac87ef12f3de5c30e9e211aa1b500587e)**(uint16_t seconds) <br>Set the time synchronization interval for the modem. |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Stream & | **[stream](class_tiny_gsm_espressif.md#a08afa97196cd984de6172824cd4cd901)** <br>Stream used to communicate with the modem. |

## Public Types Documentation

### classGsmClientESP32


### classTinyGsmESP32::GsmClientSecureESP32


### typedefregStatusType
<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>

```cpp
;
```



## Public Functions Documentation

### functionloadCACert
<a id="a1f0c00b54c4de4373c8bde18a68ceb26"></a>

```cpp
bool loadCACert(uint8_t certNumber, const char * cert, const uint16_t len)

```



- **Parameters**:
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### functionloadClientCert
<a id="aa11bae43440dd1a66a8b3e66be7299d1"></a>

```cpp
bool loadClientCert(uint8_t certNumber, const char * cert, const uint16_t len)

```



- **Parameters**:
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### functionloadPrivateKey
<a id="ae7604633676f19a5df62baf2a499576a"></a>

```cpp
bool loadPrivateKey(uint8_t keyNumber, const char * key, const uint16_t len)

```



- **Parameters**:
  - **keyNumber** The key number to load.
  - **key** The key data.
  - **len** The length of the key data.
- **Return**: True if the key was successfully loaded, false otherwise.

### functionloadCertificateByNumber
<a id="a0de17e68be2535e0f44260b9c9a6cefa"></a>

```cpp
bool loadCertificateByNumber([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, const char * cert, const uint16_t len)

```



- **Parameters**:
  - **cert_type** The type of certificate to load.
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### functiondeleteCertificateByNumber
<a id="aa8351b04e2bd1e90a71f49ebc9f2b469"></a>

```cpp
bool deleteCertificateByNumber([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber)

```



- **Parameters**:
  - **cert_type** The type of certificate to delete.
  - **certNumber** The certificate number to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

### functionprintCertificateByNumber
<a id="a9592eb4dfee250d6d8feb7b59d422136"></a>

```cpp
bool printCertificateByNumber([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, Stream & print_stream)

```



- **Parameters**:
  - **cert_type** The type of certificate to print.
  - **certNumber** The certificate number to print.
  - **print_stream** The stream to print the certificate to.
- **Return**: True if the certificate was successfully printed, false otherwise.

### functionsetTimeZone
<a id="a175beb3d365396e994c5941c44ab1a7d"></a>

```cpp
void setTimeZone(int8_t timezone, bool enable_sync = true)

```



- **Parameters**:
  - **timezone** The time zone offset in hours from UTC (e.g., -5 for EST, 1 for CET).
  - **enable_sync** Optional parameter to enable or disable SNTP time synchronization. Defaults to true (enabled).

### functionsetTimeSyncInterval
<a id="ac87ef12f3de5c30e9e211aa1b500587e"></a>

```cpp
void setTimeSyncInterval(uint16_t seconds)

```



- **Parameters**:
  - **seconds** The number of seconds between time synchronization attempts.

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



### Secure socket layer (SSL) certificate management functions



#### functionloadCertificate
<a id="a37576ebb1da4957d50bfdb00d7bfb5d4"></a>

```cpp
bool loadCertificate(const char * certificateName, const char * cert, const uint16_t len)

```


Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### functiondeleteCertificate
<a id="ae5c88e14a3e8705f6f3539b134158bb5"></a>

```cpp
bool deleteCertificate(const char * filename)

```


NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### functionprintCertificate
<a id="a3d084d7193a77544042f263ea44d0153"></a>

```cpp
bool printCertificate(const char * filename, Stream & print_stream)

```



> [!NOTE]
> For security reasons, this function may not be available for all modems.

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### functionconvertCertificate
<a id="ac424ebd0ca5eec2fe28b0cc20063f059"></a>

```cpp
bool convertCertificate([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char * filename)

```


For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### functionconvertCACertificate
<a id="a29a6ab204f3b19dab26a859590808e8f"></a>

```cpp
bool convertCACertificate(const char * ca_cert_name)

```



- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### functionconvertClientCertificates
<a id="ac88c474323560ed3772a6486dad3b2fa"></a>

```cpp
bool convertClientCertificates(const char * client_cert_name, const char * client_cert_key)

```


In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### functionconvertPSKandID
<a id="a5feec123351eb37fcad6c69c872f4d8c"></a>

```cpp
bool convertPSKandID(const char * psk, const char * pskIdent)

```


In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### functionconvertPSKTable
<a id="afd308f593e5bea36e102f005e87971e5"></a>

```cpp
bool convertPSKTable(const char * psk_table_name)

```


In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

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

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
