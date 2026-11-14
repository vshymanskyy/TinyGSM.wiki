<!--
---
title: "TinyGsmESP32"
description: "Class for the Espressif ESP32 modem, which is a Wi-Fi module with SSL support."
id: "class_tiny_gsm_e_s_p32"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/modems/TinyGsmClientESP32.h"
source_line: 134
generated_at: "2026-11-13"
---
-->

# TinyGsmESP32 (class)

**Module:** **[TinyGsmESP32](class_tiny_gsm_e_s_p32.html)**
Class for the Espressif ESP32 modem, which is a Wi-Fi module with SSL support.

> [!WARNING]
> This class is used to communicate with a module that has been programmed with the AT command firmware.

<!-- end alert -->

`#include <src/modems/TinyGsmClientESP32.h>`

Inherits from TinyGsmEspressif&lt;TinyGsmESP32, TinyGsmESP32ModemConfig&gt;, TinyGsmTCP&lt;TinyGsmESP32, TinyGsmESP32TcpConfig&gt;, TinyGsmSSL&lt;TinyGsmESP32, TinyGsmESP32SslConfig&gt;, TinyGsmTime&lt;TinyGsmESP32&gt;, TinyGsmNTP&lt;TinyGsmESP32&gt;

## Public Types

| | Name |
| --- | --- |
| class | GsmClientESP32 |
| class | GsmClientSecureESP32 |
| class | GsmSecureContextESP32 |
| typedef GsmClientESP32 | [TinyGsmClient](#ad24113eaa0def82f9c13f184a66d8006)<br>Arduino Client type for this modem. |
| typedef [GsmClientSecureESP32](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md) | [TinyGsmClientSecure](#a476bffde7c7fccbeb89697acb43eb334)<br>Secure Arduino Client type for this modem. |
| typedef [GsmSecureContextESP32](class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md) | [TinyGsmSecureContext](#aba136d6392b41d52f92f8f5b695ea2ed)<br>Security-context type for this modem. |
| typedef typename [ModemConfig::RegStatus](group__espressif__esp32.md#gad66900239d14bfe89e92613a9c678db9) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |
| typedef ::GsmSecureContext< [TinyGsmESP32](class_tiny_gsm_e_s_p32.md), [TinyGsmESP32SslConfig](struct_tiny_gsm_e_s_p32_ssl_config.md) > | [gsmSecureContext](class_tiny_gsm_s_s_l.md#a5a7349e8ade6096a0d0ff0597ffd94e0)<br>The SSL context type used by this modem. |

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
| [GsmClient](class_gsm_client.md)< [TinyGsmESP32](class_tiny_gsm_e_s_p32.md), [TinyGsmESP32TcpConfig](struct_tiny_gsm_e_s_p32_tcp_config.md) > \* | **[getClient](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7)**(uint8_t mux)<br>Look up the client registered at a mux socket. |
| [GsmClient](class_gsm_client.md)< [TinyGsmESP32](class_tiny_gsm_e_s_p32.md), [TinyGsmESP32TcpConfig](struct_tiny_gsm_e_s_p32_tcp_config.md) > \* | **[findFirstClient](class_tiny_gsm_t_c_p.md#a81c81c9e07dd8eb6f866c42cecb5390c)**(bool secure)<br>Find the first registered client of the requested type. |
| [GsmClient](class_gsm_client.md)< [TinyGsmESP32](class_tiny_gsm_e_s_p32.md), [TinyGsmESP32TcpConfig](struct_tiny_gsm_e_s_p32_tcp_config.md) > \* | **[findFirstIdleClient](class_tiny_gsm_t_c_p.md#aeb74dfa556c997d9e5cae77fefb62978)**(bool secure)<br>Find the first idle registered client of the requested type. |

## Secure socket layer (SSL) certificate management functions

| | Name |
| --- | --- |
| bool | **[loadCertificate](class_tiny_gsm_s_s_l.md#afa8ff0e3881bb5b025cb6daf2b4efa02)**(const char \* certificateName, const char \* cert, const uint16_t len)<br>Load a new certificate onto the module. |
| bool | **[deleteCertificate](class_tiny_gsm_s_s_l.md#adff60b033191fedc513c3f6c7445cca8)**(const char \* filename)<br>Delete a certificate by name from the module's filesystem. |
| bool | **[printCertificate](class_tiny_gsm_s_s_l.md#aef557d4519efee86cc40853b0b81d2cf)**(const char \* filename, Stream & print_stream)<br>Print the contents of a certificate file to a stream. |
| bool | **[convertCertificate](class_tiny_gsm_s_s_l.md#a22183a2218bb051e3ffe77956cbbdecd)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char \* filename)<br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCACertificate](class_tiny_gsm_s_s_l.md#a6aac45005be7a1ea6ea9c0bf724dce3d)**(const char \* ca_cert_name)<br>Convert a certificate authority (CA) certificate. |
| bool | **[convertClientCertificates](class_tiny_gsm_s_s_l.md#a5e2b4dbc27be176787ec442cb83601a3)**(const char \* client_cert_name, const char \* client_cert_key)<br>Convert a client certificate and its corresponding key. |
| bool | **[convertPSKandID](class_tiny_gsm_s_s_l.md#a6593bdcff80e1032d216dadedc91adc8)**(const char \* psk, const char \* pskIdent)<br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKTable](class_tiny_gsm_s_s_l.md#aad1719af492eabcff57899371c56440b)**(const char \* psk_table_name)<br>Convert a pre-shared key (PSK) table file. |
| uint8_t | **[findFirstUnassignedSSLContext](class_tiny_gsm_s_s_l.md#a1923d6ca2e9f0a3ee434a1b8d19fe97d)**(uint8_t availableContextCount = <a href="struct_tiny_gsm_ssl_config_preset.html#aa81c6a6500a34a1abebeb843d540b437" class="m-doc">SslConfig::<wbr />kContextCount</a>)<br>Find the first unassigned SSL context slot. |

## Time functions

| | Name |
| --- | --- |
| String | **[getGSMDateTime](class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)**([TinyGSMDateTimeFormat](_tiny_gsm_time_8tpp.md#a4d77a5e8d7107365e5ca6f8815ac5714) format)<br>Get the Date Time as a String. |
| bool | **[getNetworkTime](class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second, float \* timezone)<br>Get the date and time as parts. |
| bool | **[getNetworkUTCTime](class_tiny_gsm_time.md#ae8e03f2f8c124b8758383ac8c109bc9e)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second, float \* timezone)<br>Get the date and time as parts in UTC. |
| uint32_t | **[getNetworkEpoch](class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)**([TinyGSM_EpochStart](_tiny_gsm_time_8tpp.md#a5addcc95a1822928505c18c8b9b9a277) epoch = <a href="_tiny_gsm_time_8tpp.html#a5addcc95a1822928505c18c8b9b9a277a15395d0642f86c5992abbca5e56e2b29" class="m-doc">TinyGSM_EpochStart::<wbr />UNIX</a>)<br>Get the Date/Time as an epoch value. |

## NTP server functions

| | Name |
| --- | --- |
| bool | **[NTPServerSync](class_tiny_gsm_n_t_p.md#a3e05feeb030c2cce52a17432825a42f9)**(const char \* server = &quot;pool.ntp.org&quot;, int timezone_quarters = 0)<br>Synchronize the modem with an NTP server. |
| bool | **[waitForTimeSync](class_tiny_gsm_n_t_p.md#a50d239cdcd408a6448ab1e5e1b24504a)**(uint16_t timeout_s = 120)<br>Wait for the modem to synchronize with the NTP server. |

## Public Functions

| | Name |
| --- | --- |
| bool | **[loadCACert](#a1f0c00b54c4de4373c8bde18a68ceb26)**(uint8_t certNumber, const char \* cert, const uint16_t len)<br>Load a CA certificate into the modem's flash memory for SSL connections. |
| bool | **[loadClientCert](#aa11bae43440dd1a66a8b3e66be7299d1)**(uint8_t certNumber, const char \* cert, const uint16_t len)<br>Load a client certificate into the modem's flash memory for SSL connections. |
| bool | **[loadPrivateKey](#ae7604633676f19a5df62baf2a499576a)**(uint8_t keyNumber, const char \* key, const uint16_t len)<br>Load a private key into the modem's flash memory for SSL connections. |
| bool | **[loadCertificateByNumber](#a0de17e68be2535e0f44260b9c9a6cefa)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, const char \* cert, const uint16_t len)<br>Load a certificate into the modem's flash memory for SSL connections by its number. |
| bool | **[deleteCertificateByNumber](#aa8351b04e2bd1e90a71f49ebc9f2b469)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber)<br>Delete a certificate from the modem's flash memory for SSL connections by its number. |
| bool | **[printCertificateByNumber](#a9592eb4dfee250d6d8feb7b59d422136)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, uint8_t certNumber, Stream & print_stream)<br>Print a certificate from the modem's flash memory for SSL connections by its number to a stream. |
| bool | **[setTimeZone](#a2fed2f3097ac000d250d6985becc715e)**(int8_t timezone_quarters, bool enable_sync = true, const char \* server = nullptr)<br>Set the time zone for the modem and optionally enable SNTP time synchronization. |
| void | **[setTimeSyncInterval](#ac87ef12f3de5c30e9e211aa1b500587e)**(uint16_t seconds)<br>Set the time synchronization interval for the modem. |

## Public Attributes

| | Name |
| --- | --- |
| Stream & | **[stream](class_tiny_gsm_espressif.md#a08afa97196cd984de6172824cd4cd901)**<br>Stream used to communicate with the modem. |

## Public Types Documentation

### class GsmClientESP32

### class GsmClientSecureESP32

### class GsmSecureContextESP32

### typedef TinyGsmClient

<a id="ad24113eaa0def82f9c13f184a66d8006"></a>&#8203;

```cpp
;
```

### typedef TinyGsmClientSecure

<a id="a476bffde7c7fccbeb89697acb43eb334"></a>&#8203;

```cpp
;
```

### typedef TinyGsmSecureContext

<a id="aba136d6392b41d52f92f8f5b695ea2ed"></a>&#8203;

```cpp
;
```

### typedef regStatusType

<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>&#8203;

```cpp
;
```

### typedef gsmSecureContext

<a id="a5a7349e8ade6096a0d0ff0597ffd94e0"></a>&#8203;

```cpp
;
```

## Public Functions Documentation

### function loadCACert(uint8_t, const char \*, const uint16_t)

<a id="a1f0c00b54c4de4373c8bde18a68ceb26"></a>&#8203;

```cpp
bool loadCACert(uint8_t certNumber, const char * cert, const uint16_t len)
```

- **Parameters**:
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### function loadClientCert(uint8_t, const char \*, const uint16_t)

<a id="aa11bae43440dd1a66a8b3e66be7299d1"></a>&#8203;

```cpp
bool loadClientCert(uint8_t certNumber, const char * cert, const uint16_t len)
```

- **Parameters**:
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### function loadPrivateKey(uint8_t, const char \*, const uint16_t)

<a id="ae7604633676f19a5df62baf2a499576a"></a>&#8203;

```cpp
bool loadPrivateKey(uint8_t keyNumber, const char * key, const uint16_t len)
```

- **Parameters**:
  - **keyNumber** The key number to load.
  - **key** The key data.
  - **len** The length of the key data.
- **Return**: True if the key was successfully loaded, false otherwise.

### function loadCertificateByNumber(CertificateType, uint8_t, const char \*, const uint16_t)

<a id="a0de17e68be2535e0f44260b9c9a6cefa"></a>&#8203;

```cpp
bool loadCertificateByNumber(CertificateType cert_type, uint8_t certNumber, const char * cert, const uint16_t len)
```

- **Parameters**:
  - **cert_type** The type of certificate to load.
  - **certNumber** The certificate number to load.
  - **cert** The certificate data.
  - **len** The length of the certificate data.
- **Return**: True if the certificate was successfully loaded, false otherwise.

### function deleteCertificateByNumber(CertificateType, uint8_t)

<a id="aa8351b04e2bd1e90a71f49ebc9f2b469"></a>&#8203;

```cpp
bool deleteCertificateByNumber(CertificateType cert_type, uint8_t certNumber)
```

- **Parameters**:
  - **cert_type** The type of certificate to delete.
  - **certNumber** The certificate number to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

### function printCertificateByNumber(CertificateType, uint8_t, Stream &)

<a id="a9592eb4dfee250d6d8feb7b59d422136"></a>&#8203;

```cpp
bool printCertificateByNumber(CertificateType cert_type, uint8_t certNumber, Stream & print_stream)
```

- **Parameters**:
  - **cert_type** The type of certificate to print.
  - **certNumber** The certificate number to print.
  - **print_stream** The stream to print the certificate to.
- **Return**: True if the certificate was successfully printed, false otherwise.

### function setTimeZone(int8_t, bool, const char \*)

<a id="a2fed2f3097ac000d250d6985becc715e"></a>&#8203;

```cpp
bool setTimeZone(int8_t timezone_quarters, bool enable_sync = true, const char * server = nullptr)
```

> [!NOTE]
> getNetworkTime and getNetworkUTCTime both require a float which they will fill with a timezone in **decimal hours**. `<a href="class_tiny_gsm_n_t_p.html#a3e05feeb030c2cce52a17432825a42f9" class="m-doc">NTPServerSync</a>` and `<a href="class_tiny_gsm_e_s_p32.html#a2fed2f3097ac000d250d6985becc715e" class="m-doc">setTimeZone</a>`, however, require an integer timezone in **quarter hours** as input..

<!-- end alert -->

- **Parameters**:
  - **timezone_quarters** The time zone offset from UTC in **quarter hours**
  - **enable_sync** Optional parameter to enable or disable SNTP time synchronization. Defaults to true (enabled).
  - **server** The NTP server to use
- **Return**: True if the module accepted the new timezone, false otherwise.

### function setTimeSyncInterval(uint16_t)

<a id="ac87ef12f3de5c30e9e211aa1b500587e"></a>&#8203;

```cpp
void setTimeSyncInterval(uint16_t seconds)
```

- **Parameters**:
  - **seconds** The number of seconds between time synchronization attempts.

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
GsmClient< TinyGsmESP32, TinyGsmESP32TcpConfig > * getClient(uint8_t mux)
```

The returned pointer is borrowed from the application-owned client registry. It becomes invalid if that client is destroyed, detached, or reinitialized.

- **Parameters**:
  - **mux** The zero-indexed position in the modem's socket array.
- **Return**: The registered client, or <code>nullptr</code> if the mux is invalid or no client is registered there.

#### function findFirstClient(bool)

<a id="a81c81c9e07dd8eb6f866c42cecb5390c"></a>&#8203;

```cpp
GsmClient< TinyGsmESP32, TinyGsmESP32TcpConfig > * findFirstClient(bool secure)
```

This performs only a local socket-array search and does not communicate with the modem. For dynamic-mux modems, the array contains only clients whose mux has already been assigned and registered during a connection. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching registered client, or <code>nullptr</code> if none is registered.

#### function findFirstIdleClient(bool)

<a id="aeb74dfa556c997d9e5cae77fefb62978"></a>&#8203;

```cpp
GsmClient< TinyGsmESP32, TinyGsmESP32TcpConfig > * findFirstIdleClient(bool secure)
```

This helper applies only to static-mux modems. Calling connected() may communicate with the modem while checking whether a matching client is idle. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching disconnected client, or <code>nullptr</code> if none is available or the modem uses dynamic mux assignment.

### Secure socket layer (SSL) certificate management functions

#### function loadCertificate(const char \*, const char \*, const uint16_t)

<a id="afa8ff0e3881bb5b025cb6daf2b4efa02"></a>&#8203;

```cpp
bool loadCertificate(const char * certificateName, const char * cert, const uint16_t len)
```

Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### function deleteCertificate(const char \*)

<a id="adff60b033191fedc513c3f6c7445cca8"></a>&#8203;

```cpp
bool deleteCertificate(const char * filename)
```

NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### function printCertificate(const char \*, Stream &)

<a id="aef557d4519efee86cc40853b0b81d2cf"></a>&#8203;

```cpp
bool printCertificate(const char * filename, Stream & print_stream)
```

> [!NOTE]
> For security reasons, this function may not be available for all modems.

<!-- end alert -->

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### function convertCertificate(CertificateType, const char \*)

<a id="a22183a2218bb051e3ffe77956cbbdecd"></a>&#8203;

```cpp
bool convertCertificate(CertificateType cert_type, const char * filename)
```

For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### function convertCACertificate(const char \*)

<a id="a6aac45005be7a1ea6ea9c0bf724dce3d"></a>&#8203;

```cpp
bool convertCACertificate(const char * ca_cert_name)
```

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### function convertClientCertificates(const char \*, const char \*)

<a id="a5e2b4dbc27be176787ec442cb83601a3"></a>&#8203;

```cpp
bool convertClientCertificates(const char * client_cert_name, const char * client_cert_key)
```

In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### function convertPSKandID(const char \*, const char \*)

<a id="a6593bdcff80e1032d216dadedc91adc8"></a>&#8203;

```cpp
bool convertPSKandID(const char * psk, const char * pskIdent)
```

In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

> [!NOTE]
> On modems that do not require key conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### function convertPSKTable(const char \*)

<a id="aad1719af492eabcff57899371c56440b"></a>&#8203;

```cpp
bool convertPSKTable(const char * psk_table_name)
```

In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

> [!NOTE]
> On modems that do not require PSK table conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

#### function findFirstUnassignedSSLContext(uint8_t)

<a id="a1923d6ca2e9f0a3ee434a1b8d19fe97d"></a>&#8203;

```cpp
uint8_t findFirstUnassignedSSLContext(uint8_t availableContextCount = <a href="struct_tiny_gsm_ssl_config_preset.html#aa81c6a6500a34a1abebeb843d540b437" class="m-doc">SslConfig::<wbr />kContextCount</a>)
```

- **Parameters**:
  - **availableContextCount** The number of context slots to scan.
- **Return**: The first available slot index, or uint8_t(-1) if none are free.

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

### NTP server functions

#### function NTPServerSync(const char \*, int)

<a id="a3e05feeb030c2cce52a17432825a42f9"></a>&#8203;

```cpp
bool NTPServerSync(const char * server = &quot;pool.ntp.org&quot;, int timezone_quarters = 0)
```

> [!TIP]
> In versions 0.12.0 and prior, this function returned a byte, the meaning of which varied by modem. In some cases the return value indicated success with 0 and failure with other codes. In the current version, it returns a boolean indicating success or failure.

<!-- end alert -->

> [!CAUTION]
> The range of the TimeZone parameter is typically -47 to +48, corresponding to -11.75 to +12 hours in quarter-hour increments.

<!-- end alert -->

> [!NOTE]
> getNetworkTime and getNetworkUTCTime both require a float which they will fill with a timezone in **decimal hours**. `<a href="class_tiny_gsm_n_t_p.html#a3e05feeb030c2cce52a17432825a42f9" class="m-doc">NTPServerSync</a>` and `setTimeZone`, however, require an integer timezone in **quarter hours** as input..

<!-- end alert -->

- **Parameters**:
  - **server** The NTP server to use
  - **timezone_quarters** The timezone offset from UTC, in quarter-hours (15-minute increments)
- **Return**: True if the synchronization was successful, false otherwise.

#### function waitForTimeSync(uint16_t)

<a id="a50d239cdcd408a6448ab1e5e1b24504a"></a>&#8203;

```cpp
bool waitForTimeSync(uint16_t timeout_s = 120)
```

> [!IMPORTANT]
> This function may block for up to 10 seconds **longer** than the provided timeout. The modem may take up to 10 seconds to return after being asked to synchronize the time.

<!-- end alert -->

- **Parameters**:
  - **timeout_s** The timeout in seconds
- **Return**: True if the modem synchronized successfully, false otherwise.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
