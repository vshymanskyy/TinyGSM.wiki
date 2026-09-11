---
title: TinyGsmSim7000SSL
---

# TinyGsmSim7000SSL (class)

**Module:** **[TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.html)**

Class for the SIMCOM SIM7000 with SSL support using the SSL application.

`#include <src/TinyGsmClientSIM7000SSL.h>`

Inherits from TinyGsmSim70xx&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLModemConfig&gt;, TinyGsmTCP&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLTcpConfig&gt;, TinyGsmSSL&lt;TinyGsmSim7000SSL&gt;, TinyGsmSMS&lt;TinyGsmSim7000SSL&gt;, TinyGsmGSMLocation&lt;TinyGsmSim7000SSL&gt;, TinyGsmTime&lt;TinyGsmSim7000SSL&gt;, TinyGsmNTP&lt;TinyGsmSim7000SSL&gt;, TinyGsmBattery&lt;TinyGsmSim7000SSL&gt;

## Public Types

|                | Name           |
| -------------- | -------------- |
| class | GsmClientSim7000SSL <br>Inner client. |
| class | TinyGsmSim7000SSL::GsmClientSecureSim7000SSL <br>Inner secure client. |
| typedef [GsmClientSecureSim7000SSL](class_tiny_gsm_sim7000_s_s_l_1_1_gsm_client_secure_sim7000_s_s_l.md) | [GsmClientSecureSIM7000SSL](#a46ce96f375d293faaeebfc0c279de7fe) <br>Typedef for backward compatibility. |
| typedef typename [ModemConfig::RegStatus](../modules/group__simcom__sim70xx.md#ga1a1a4b2205048e9327b5df1468487481) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |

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

## Public Functions

|                | Name           |
| -------------- | -------------- |
| bool | **[configureSSLContext](#a1ae35b2377bda215da38384924aa7057)**(uint8_t context_id, const char * sni, [SSLAuthMode](../files/_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, [SSLVersion](../files/_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion) <br>Configure the SSL context for the modem. |
| bool | **[applySSLCertificates](#a6dcb06b347a8518bc64b4ecb2f460fcb)**(uint8_t mux, [SSLAuthMode](../files/_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, const char * CAcertName, const char * clientCertName, const char * clientKeyName) <br>Apply SSL certificates to the specified connection. |
| bool | **[applySSLPSK](#a6b031a90d1e5da407001f35018794b06)**(uint8_t mux, const char * pskTableName) <br>Apply SSL pre-shared key (PSK) to the specified connection. |
| bool | **[linkSSLContext](#a057a11f530ffadb6c5eeeadfe60aad44)**(uint8_t mux, uint8_t context_id) <br>Link the SSL context to a specific connection (mux). |
| String | **[getNetworkModes](class_tiny_gsm_sim70xx.md#a268a375e537d145985f6125f3d286f18)**() <br>Get the available network modes of the modem. |
| int16_t | **[getNetworkMode](class_tiny_gsm_sim70xx.md#a58c6648da882fd8ccb56ec7fdfcf6d6f)**() <br>Get the current network mode of the modem. |
| bool | **[setNetworkMode](class_tiny_gsm_sim70xx.md#a9d65cd4f95243878eb0fd105d3695f7b)**(uint8_t mode) <br>Set the network mode of the modem. |
| String | **[getPreferredModes](class_tiny_gsm_sim70xx.md#a5273db44a8bfc91c12f886d010072d8f)**() <br>Get the available preferred network modes of the modem. |
| int16_t | **[getPreferredMode](class_tiny_gsm_sim70xx.md#a1871b4c4c510098414e11299c9cf921b)**() <br>Get the current preferred network mode of the modem. |
| bool | **[setPreferredMode](class_tiny_gsm_sim70xx.md#a5f76cbbcbc824a358dc0e04738a38e16)**(uint8_t mode) <br>Set the preferred network mode of the modem. |
| bool | **[getNetworkSystemMode](class_tiny_gsm_sim70xx.md#a559092f61fe3268296a30d7fc6ec5661)**(bool & n, int16_t & stat) <br>Get the network system mode of the modem. |
| bool | **[setNetworkSystemMode](class_tiny_gsm_sim70xx.md#ab06db37e92c6732c55ca289e0887a54a)**(bool n) <br>Set the network system mode of the modem. |

## Public Attributes

|                | Name           |
| -------------- | -------------- |
| Stream & | **[stream](class_tiny_gsm_sim70xx.md#ae0822b8efe8751d6e0cd43a815fd10e8)** <br>Stream used to communicate with the modem. |

## Public Types Documentation

### classGsmClientSim7000SSL


### classTinyGsmSim7000SSL::GsmClientSecureSim7000SSL


### typedefGsmClientSecureSIM7000SSL
<a id="a46ce96f375d293faaeebfc0c279de7fe"></a>

```cpp
;
```



### typedefregStatusType
<a id="aaea225677f054ad2f5ea23918b11e7f0"></a>

```cpp
;
```



## Public Functions Documentation

### functionconfigureSSLContext
<a id="a1ae35b2377bda215da38384924aa7057"></a>

```cpp
bool configureSSLContext(uint8_t context_id, const char * sni, [SSLAuthMode](../files/_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, [SSLVersion](../files/_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion)

```



- **Parameters**:
  - **context_id** The SSL context ID.
  - **sni** The Server Name Indication (SNI) for the SSL connection.
  - **sslAuthMode** The SSL authentication mode.
  - **sslVersion** The SSL version.
- **Return**: True if the operation was successful, false otherwise.

### functionapplySSLCertificates
<a id="a6dcb06b347a8518bc64b4ecb2f460fcb"></a>

```cpp
bool applySSLCertificates(uint8_t mux, [SSLAuthMode](../files/_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, const char * CAcertName, const char * clientCertName, const char * clientKeyName)

```



- **Parameters**:
  - **mux** The <strong>zero-indexed</strong> position of the client in the modem&#x27;s socket array.
  - **sslAuthMode** The SSL authentication mode.
  - **CAcertName** The CA certificate name.
  - **clientCertName** The client certificate name.
  - **clientKeyName** The client key name.
- **Return**: True if the operation was successful, false otherwise.

### functionapplySSLPSK
<a id="a6b031a90d1e5da407001f35018794b06"></a>

```cpp
bool applySSLPSK(uint8_t mux, const char * pskTableName)

```



- **Parameters**:
  - **mux** The <strong>zero-indexed</strong> position of the client in the modem&#x27;s socket array.
  - **pskTableName** The PSK table name.
- **Return**: True if the operation was successful, false otherwise.

### functionlinkSSLContext
<a id="a057a11f530ffadb6c5eeeadfe60aad44"></a>

```cpp
bool linkSSLContext(uint8_t mux, uint8_t context_id)

```



- **Parameters**:
  - **mux** The <strong>zero-indexed</strong> position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
- **Return**: True if the operation was successful, false otherwise.

### functiongetNetworkModes
<a id="a268a375e537d145985f6125f3d286f18"></a>

```cpp
String getNetworkModes()

```



- **Return**: A string representing the available network modes.

### functiongetNetworkMode
<a id="a58c6648da882fd8ccb56ec7fdfcf6d6f"></a>

```cpp
int16_t getNetworkMode()

```



- **Return**: The current network mode as an integer.

### functionsetNetworkMode
<a id="a9d65cd4f95243878eb0fd105d3695f7b"></a>

```cpp
bool setNetworkMode(uint8_t mode)

```



- **Parameters**:
  - **mode** The network mode to set.
- **Return**: True if the operation was successful, false otherwise.

### functiongetPreferredModes
<a id="a5273db44a8bfc91c12f886d010072d8f"></a>

```cpp
String getPreferredModes()

```



- **Return**: A string representing the available preferred network modes.

### functiongetPreferredMode
<a id="a1871b4c4c510098414e11299c9cf921b"></a>

```cpp
int16_t getPreferredMode()

```



- **Return**: The current preferred network mode as an integer.

### functionsetPreferredMode
<a id="a5f76cbbcbc824a358dc0e04738a38e16"></a>

```cpp
bool setPreferredMode(uint8_t mode)

```



- **Parameters**:
  - **mode** <p>The preferred network mode to set.</p><ul><li>1 CAT-M</li><li>2 NB-IoT</li><li>3 CAT-M and NB-IoT</li></ul>
- **Return**: True if the operation was successful, false otherwise.

### functiongetNetworkSystemMode
<a id="a559092f61fe3268296a30d7fc6ec5661"></a>

```cpp
bool getNetworkSystemMode(bool & n, int16_t & stat)

```



- **Parameters**:
  - **n** A reference to a boolean that will be set to true if the modem is in automatic reporting mode, false otherwise.
  - **stat** A reference to an integer that will be set to the current service status. 0 if not connected.
- **Return**: True if the operation was successful, false otherwise.

### functionsetNetworkSystemMode
<a id="ab06db37e92c6732c55ca289e0887a54a"></a>

```cpp
bool setNetworkSystemMode(bool n)

```



- **Parameters**:
  - **n** A boolean indicating whether to enable automatic reporting of the system mode info.
- **Return**: True if the operation was successful, false otherwise.

## Public Attributes Documentation

### variablestream
<a id="ae0822b8efe8751d6e0cd43a815fd10e8"></a>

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

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
