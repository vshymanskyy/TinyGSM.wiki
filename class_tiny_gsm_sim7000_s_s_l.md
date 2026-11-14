<!--
---
title: "TinyGsmSim7000SSL"
description: "Class for the SIMCOM SIM7000 with SSL support using the SSL application."
id: "class_tiny_gsm_sim7000_s_s_l"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/modems/TinyGsmClientSIM7000SSL.h"
source_line: 88
generated_at: "2026-11-13"
---
-->

# TinyGsmSim7000SSL (class)

**Module:** **[TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.html)**
Class for the SIMCOM SIM7000 with SSL support using the SSL application.

`#include <src/modems/TinyGsmClientSIM7000SSL.h>`

Inherits from TinyGsmSim70xx&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLModemConfig&gt;, TinyGsmTCP&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLTcpConfig&gt;, TinyGsmSSL&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLSslConfig&gt;, TinyGsmSMS&lt;TinyGsmSim7000SSL&gt;, TinyGsmGSMLocation&lt;TinyGsmSim7000SSL&gt;, TinyGsmTime&lt;TinyGsmSim7000SSL&gt;, TinyGsmNTP&lt;TinyGsmSim7000SSL&gt;, TinyGsmBattery&lt;TinyGsmSim7000SSL&gt;

## Public Types

| | Name |
| --- | --- |
| class | GsmClientSim7000SSL |
| class | GsmClientSecureSim7000SSL |
| class | GsmSecureContextSim7000SSL |
| typedef [GsmClientSecureSim7000SSL](class_tiny_gsm_sim7000_s_s_l_1_1_gsm_client_secure_sim7000_s_s_l.md) | [GsmClientSecureSIM7000SSL](#a46ce96f375d293faaeebfc0c279de7fe)<br>Typedef for backward compatibility. |
| typedef GsmClientSim7000SSL | [TinyGsmClient](#a6b860228a27068ac99383a4f0634b9ad)<br>Arduino Client type for this modem. |
| typedef [GsmClientSecureSim7000SSL](class_tiny_gsm_sim7000_s_s_l_1_1_gsm_client_secure_sim7000_s_s_l.md) | [TinyGsmClientSecure](#aad0223d92f58fe5baa99eda8656fb757)<br>Secure Arduino Client type for this modem. |
| typedef [GsmSecureContextSim7000SSL](class_tiny_gsm_sim7000_s_s_l_1_1_gsm_secure_context_sim7000_s_s_l.md) | [TinyGsmSecureContext](#af362cd73b91a3bcc762f2aede3b67ac4)<br>Security-context type for this modem. |
| typedef typename [ModemConfig::RegStatus](group__simcom__sim70xx.md#ga1a1a4b2205048e9327b5df1468487481) | [regStatusType](class_tiny_gsm_modem.md#aaea225677f054ad2f5ea23918b11e7f0) |
| typedef ::GsmSecureContext< [TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.md), [TinyGsmSim7000SSLSslConfig](struct_tiny_gsm_sim7000_s_s_l_ssl_config.md) > | [gsmSecureContext](class_tiny_gsm_s_s_l.md#a5a7349e8ade6096a0d0ff0597ffd94e0)<br>The SSL context type used by this modem. |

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

## SIM card functions

| | Name |
| --- | --- |
| bool | **[simUnlock](class_tiny_gsm_cellular_data.md#a46b40b70163ca37dd1883f6e1bec7272)**(const char \* pin)<br>Unlock the SIM card with a PIN code. |
| String | **[getSimCCID](class_tiny_gsm_cellular_data.md#a2394167c2b2c642ace167c119c3deeb4)**()<br>Get the SIM card's CCID via AT+CCID. |
| String | **[getIMEI](class_tiny_gsm_cellular_data.md#a3f0b243a229a2aff6734338079d2e4e0)**()<br>Get the modem's TA Serial Number Identification (IMEI) via AT+GSN. |
| String | **[getIMSI](class_tiny_gsm_cellular_data.md#a347b32fc42b5e83a9de8c1aed89f2b8f)**()<br>Get the modem's International Mobile Subscriber Identity (IMSI) via AT+CIMI. |
| [SimStatus](_tiny_gsm_cellular_data_8tpp.md#a88faf9e645594ddb7300d159bc0fe5e0) | **[getSimStatus](class_tiny_gsm_cellular_data.md#aa8dce718093a53a8be05dd75958f721b)**(uint32_t timeout_ms = 10000L)<br>Get the SIM card status. |

## Cellular data functions

> [!TIP]
> These functions are labeled `GPRS` for historical reasons - when the library was first developed, GPRS was the primary cellular data technology.

<!-- end alert -->
| | Name |
| --- | --- |
| bool | **[dataConnect](class_tiny_gsm_cellular_data.md#a3f5c815c342ec843815275714f49ea38)**(const char \* apn, const char \* user = nullptr, const char \* pwd = nullptr)<br>Connect to a cellular data network. |
| bool | **[dataDisconnect](class_tiny_gsm_cellular_data.md#a9cd2d7200cca08f6c77c5d0d7ad23297)**()<br>Disconnect from the cellular data network. |
| bool | **[isDataConnected](class_tiny_gsm_cellular_data.md#a1986a60dd0359e7f7fcc00714bb7b596)**()<br>Check if currently attached to the cellular data network. |
| bool | **[gprsConnect](class_tiny_gsm_cellular_data.md#a5e70cb2c0089d90785b4fbacad7d9cc6)**(const char \* apn, const char \* user = nullptr, const char \* pwd = nullptr)<br>Connect to a cellular data network. |
| bool | **[gprsDisconnect](class_tiny_gsm_cellular_data.md#a9d9449ead109f7cd29c1f1a51b05262c)**()<br>Disconnect from the cellular data network. |
| bool | **[isGprsConnected](class_tiny_gsm_cellular_data.md#a5320772696eee50a92607c08aeffe4f5)**()<br>Check if currently attached to the cellular data network. |
| String | **[getOperator](class_tiny_gsm_cellular_data.md#a9f2024e87d6ee10f9ba63ba2d3803d83)**()<br>Get the current network operator. |
| String | **[getProvider](class_tiny_gsm_cellular_data.md#a24b68e67990b72c3f27e2878ef4c6c36)**()<br>Get the current network provider. |

## GPS (GNSS, GLONASS) functions

| | Name |
| --- | --- |
| bool | **[enableGPS](class_tiny_gsm_g_p_s.md#a2e2ba379f9703e75cd9fcccbaa612b14)**()<br>Enable the GPS module. |
| bool | **[disableGPS](class_tiny_gsm_g_p_s.md#a0a241f7bc6888f1f3029bf05a3eb7447)**()<br>Disable the GPS module. |
| String | **[getGPSraw](class_tiny_gsm_g_p_s.md#a72ee31b48c9c88b9e58e0990a49fc070)**()<br>Get the raw GPS data string. |
| bool | **[getGPS](class_tiny_gsm_g_p_s.md#a74e228fb9ee58595c6d009a1cc1ed299)**(float \* lat, float \* lon, float \* speed = 0, float \* alt = 0, int \* vsat = 0, int \* usat = 0, float \* accuracy = 0, int \* year = 0, int \* month = 0, int \* day = 0, int \* hour = 0, int \* minute = 0, int \* second = 0)<br>Get the GPS location data. |
| bool | **[getGPSTime](class_tiny_gsm_g_p_s.md#a80b8c15b45600f4ea898ed3a6050c0d4)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second)<br>Get the time associated with the GPS data. |
| String | **[setGNSSMode](class_tiny_gsm_g_p_s.md#a06c014af9726e678f7ca075a7861b840)**(uint8_t mode, bool dpo)<br>Set the GNSS mode. |
| uint8_t | **[getGNSSMode](class_tiny_gsm_g_p_s.md#a4890bbf0e624e696509d5fb196d50b3a)**()<br>Get the current GNSS mode. |

## Socket listening functions

| | Name |
| --- | --- |
| void | **[maintain](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)**()<br>Maintain the modem connection and check for incoming data. |
| uint8_t | **[findFirstUnassignedMux](class_tiny_gsm_t_c_p.md#adbba649e6d8ebc2bf4ff4070c74cb37a)**(uint8_t availableMuxCount = <a href="struct_tiny_gsm_tcp_config_preset.html#a1ffc8e0be441e7343abad5e2846a3114" class="m-doc">TcpConfig::<wbr />kMuxCount</a>)<br>Find the number of the first unassigned mux socket. |
| [GsmClient](class_gsm_client.md)< [TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.md), [TinyGsmSim7000SSLTcpConfig](struct_tiny_gsm_sim7000_s_s_l_tcp_config.md) > \* | **[getClient](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7)**(uint8_t mux)<br>Look up the client registered at a mux socket. |
| [GsmClient](class_gsm_client.md)< [TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.md), [TinyGsmSim7000SSLTcpConfig](struct_tiny_gsm_sim7000_s_s_l_tcp_config.md) > \* | **[findFirstClient](class_tiny_gsm_t_c_p.md#a81c81c9e07dd8eb6f866c42cecb5390c)**(bool secure)<br>Find the first registered client of the requested type. |
| [GsmClient](class_gsm_client.md)< [TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.md), [TinyGsmSim7000SSLTcpConfig](struct_tiny_gsm_sim7000_s_s_l_tcp_config.md) > \* | **[findFirstIdleClient](class_tiny_gsm_t_c_p.md#aeb74dfa556c997d9e5cae77fefb62978)**(bool secure)<br>Find the first idle registered client of the requested type. |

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

## Text messaging (SMS) functions

| | Name |
| --- | --- |
| String | **[sendUSSD](class_tiny_gsm_s_m_s.md#a0d0e6c715e06650381620ec1417edcfd)**(const String & code)<br>Send a USSD code to the network. |
| bool | **[sendSMS](class_tiny_gsm_s_m_s.md#afbbd31f4c58b16319bef3e3b9e42b5dd)**(const String & number, const String & text)<br>Send an SMS message. |
| bool | **[sendSMS_UTF16](class_tiny_gsm_s_m_s.md#a430127e129d6fb41b643a0364deca94b)**(const char \*const number, const void \* text, size_t len)<br>Send an SMS message in UTF-16 encoding. |

## GSM location functions

| | Name |
| --- | --- |
| String | **[getGsmLocationRaw](class_tiny_gsm_g_s_m_location.md#af00b039ec514996fda8e509f84c48066)**()<br>Get the raw GSM location data. |
| String | **[getGsmLocation](class_tiny_gsm_g_s_m_location.md#a58c3f3447ffd2b0971193c01cd3b249c)**()<br>Get the GSM location data. |
| bool | **[getGsmLocationTime](class_tiny_gsm_g_s_m_location.md#ad75df6e99b6198fa36a881747526b86b)**(int \* year, int \* month, int \* day, int \* hour, int \* minute, int \* second)<br>Get the time attached to the GSM location data. |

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

## Battery functions

| | Name |
| --- | --- |
| int16_t | **[getBattVoltage](class_tiny_gsm_battery.md#af41311b4c55dea716a0ef6afd14846ac)**()<br>Get the current battery voltage. |
| int8_t | **[getBattPercent](class_tiny_gsm_battery.md#a349ded65e22bc04beb5dd320b58965d6)**()<br>Get the current battery percent. |
| int8_t | **[getBattChargeState](class_tiny_gsm_battery.md#ac2179871063de50df9e3134a049f68b0)**()<br>Get the battery charging state. |
| bool | **[getBattStats](class_tiny_gsm_battery.md#a0aeea9308d460dcd811089c5821eada3)**(int8_t & chargeState, int8_t & percent, int16_t & milliVolts)<br>Get the all battery state. |

## Public Functions

| | Name |
| --- | --- |
| bool | **[configureSSLContext](#ae9d6ead6ea35441377faaa552e787518)**(uint8_t context_id, [SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion)<br>Configure the SSL context for the modem. |
| bool | **[configureSSLContext](#a160056ff0883051da2a0aa9aa45d8a11)**(uint8_t context_id)<br>Configure the SSL context for the modem. |
| bool | **[configureSSLSNI](#a678fcb3beda533abc5d726fd60ee7a5e)**(uint8_t context_id, const char \* sni)<br>Apply hostname-dependent SNI to an SSL context. |
| bool | **[applySSLCertificates](#adfba412db6f9bd8a4a05f4d272f55d68)**(uint8_t mux, uint8_t context_id, [SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, const char \* CAcertName, const char \* clientCertName, const char \* clientKeyName)<br>Apply SSL certificates to the specified connection. |
| bool | **[applySSLCertificates](#a8e5890f324163373e6cd9c3407d688e7)**(uint8_t mux, uint8_t context_id)<br>Apply SSL certificates to the specified connection. |
| bool | **[applySSLPSK](#a21ec57c3496f387eed21cca87d844ff9)**(uint8_t mux, uint8_t context_id, const char \* pskTableName)<br>Apply SSL pre-shared key (PSK) to the specified connection. |
| bool | **[applySSLPSK](#ac86fdeb5e38d4364177785c4a07258b0)**(uint8_t mux, uint8_t context_id)<br>Apply SSL pre-shared key (PSK) to the specified connection. |
| bool | **[linkSSLContext](#a057a11f530ffadb6c5eeeadfe60aad44)**(uint8_t mux, uint8_t context_id)<br>Link the SSL context to a specific connection (mux). |
| String | **[getNetworkModes](class_tiny_gsm_sim70xx.md#a268a375e537d145985f6125f3d286f18)**()<br>Get the available network modes of the modem. |
| int16_t | **[getNetworkMode](class_tiny_gsm_sim70xx.md#a58c6648da882fd8ccb56ec7fdfcf6d6f)**()<br>Get the current network mode of the modem. |
| bool | **[setNetworkMode](class_tiny_gsm_sim70xx.md#a9d65cd4f95243878eb0fd105d3695f7b)**(uint8_t mode)<br>Set the network mode of the modem. |
| String | **[getPreferredModes](class_tiny_gsm_sim70xx.md#a5273db44a8bfc91c12f886d010072d8f)**()<br>Get the available preferred network modes of the modem. |
| int16_t | **[getPreferredMode](class_tiny_gsm_sim70xx.md#a1871b4c4c510098414e11299c9cf921b)**()<br>Get the current preferred network mode of the modem. |
| bool | **[setPreferredMode](class_tiny_gsm_sim70xx.md#a5f76cbbcbc824a358dc0e04738a38e16)**(uint8_t mode)<br>Set the preferred network mode of the modem. |
| bool | **[getNetworkSystemMode](class_tiny_gsm_sim70xx.md#a559092f61fe3268296a30d7fc6ec5661)**(bool & n, int16_t & stat)<br>Get the network system mode of the modem. |
| bool | **[setNetworkSystemMode](class_tiny_gsm_sim70xx.md#ab06db37e92c6732c55ca289e0887a54a)**(bool n)<br>Set the network system mode of the modem. |

## Public Attributes

| | Name |
| --- | --- |
| Stream & | **[stream](class_tiny_gsm_sim70xx.md#ae0822b8efe8751d6e0cd43a815fd10e8)**<br>Stream used to communicate with the modem. |

## Public Types Documentation

### class GsmClientSim7000SSL

### class GsmClientSecureSim7000SSL

### class GsmSecureContextSim7000SSL

### typedef GsmClientSecureSIM7000SSL

<a id="a46ce96f375d293faaeebfc0c279de7fe"></a>&#8203;

```cpp
;
```

### typedef TinyGsmClient

<a id="a6b860228a27068ac99383a4f0634b9ad"></a>&#8203;

```cpp
;
```

### typedef TinyGsmClientSecure

<a id="aad0223d92f58fe5baa99eda8656fb757"></a>&#8203;

```cpp
;
```

### typedef TinyGsmSecureContext

<a id="af362cd73b91a3bcc762f2aede3b67ac4"></a>&#8203;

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

### function configureSSLContext(uint8_t, SSLAuthMode, SSLVersion)

<a id="ae9d6ead6ea35441377faaa552e787518"></a>&#8203;

```cpp
bool configureSSLContext(uint8_t context_id, SSLAuthMode sslAuthMode, SSLVersion sslVersion)
```

- **Parameters**:
  - **context_id** The SSL context ID.
  - **sslAuthMode** The SSL authentication mode.
  - **sslVersion** The SSL version.
- **Return**: True if the operation was successful, false otherwise.

### function configureSSLContext(uint8_t)

<a id="a160056ff0883051da2a0aa9aa45d8a11"></a>&#8203;

```cpp
bool configureSSLContext(uint8_t context_id)
```

- **Parameters**:
  - **context_id** The SSL context ID.
- **Return**: True if the operation was successful, false otherwise.

### function configureSSLSNI(uint8_t, const char \*)

<a id="a678fcb3beda533abc5d726fd60ee7a5e"></a>&#8203;

```cpp
bool configureSSLSNI(uint8_t context_id, const char * sni)
```

- **Parameters**:
  - **context_id** The SSL context ID.
  - **sni** The Server Name Indication for this connection.
- **Return**: True if the operation was successful, false otherwise.

### function applySSLCertificates(uint8_t, uint8_t, SSLAuthMode, const char \*, const char \*, const char \*)

<a id="adfba412db6f9bd8a4a05f4d272f55d68"></a>&#8203;

```cpp
bool applySSLCertificates(uint8_t mux, uint8_t context_id, SSLAuthMode sslAuthMode, const char * CAcertName, const char * clientCertName, const char * clientKeyName)
```

- **Parameters**:
  - **mux** The **zero-indexed** position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
  - **sslAuthMode** The SSL authentication mode.
  - **CAcertName** The CA certificate name.
  - **clientCertName** The client certificate name.
  - **clientKeyName** The client key name.
- **Return**: True if the operation was successful, false otherwise.

### function applySSLCertificates(uint8_t, uint8_t)

<a id="a8e5890f324163373e6cd9c3407d688e7"></a>&#8203;

```cpp
bool applySSLCertificates(uint8_t mux, uint8_t context_id)
```

- **Parameters**:
  - **mux** The **zero-indexed** position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
- **Return**: True if the operation was successful, false otherwise.

### function applySSLPSK(uint8_t, uint8_t, const char \*)

<a id="a21ec57c3496f387eed21cca87d844ff9"></a>&#8203;

```cpp
bool applySSLPSK(uint8_t mux, uint8_t context_id, const char * pskTableName)
```

- **Parameters**:
  - **mux** The **zero-indexed** position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
  - **pskTableName** The PSK table name.
- **Return**: True if the operation was successful, false otherwise.

### function applySSLPSK(uint8_t, uint8_t)

<a id="ac86fdeb5e38d4364177785c4a07258b0"></a>&#8203;

```cpp
bool applySSLPSK(uint8_t mux, uint8_t context_id)
```

- **Parameters**:
  - **mux** The **zero-indexed** position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
- **Return**: True if the operation was successful, false otherwise.

### function linkSSLContext(uint8_t, uint8_t)

<a id="a057a11f530ffadb6c5eeeadfe60aad44"></a>&#8203;

```cpp
bool linkSSLContext(uint8_t mux, uint8_t context_id)
```

- **Parameters**:
  - **mux** The **zero-indexed** position of the client in the modem&#x27;s socket array.
  - **context_id** The SSL context ID.
- **Return**: True if the operation was successful, false otherwise.

### function getNetworkModes()

<a id="a268a375e537d145985f6125f3d286f18"></a>&#8203;

```cpp
String getNetworkModes()
```

- **Return**: A string representing the available network modes.

### function getNetworkMode()

<a id="a58c6648da882fd8ccb56ec7fdfcf6d6f"></a>&#8203;

```cpp
int16_t getNetworkMode()
```

- **Return**: The current network mode as an integer.

### function setNetworkMode(uint8_t)

<a id="a9d65cd4f95243878eb0fd105d3695f7b"></a>&#8203;

```cpp
bool setNetworkMode(uint8_t mode)
```

- **Parameters**:
  - **mode** The network mode to set.
- **Return**: True if the operation was successful, false otherwise.

### function getPreferredModes()

<a id="a5273db44a8bfc91c12f886d010072d8f"></a>&#8203;

```cpp
String getPreferredModes()
```

- **Return**: A string representing the available preferred network modes.

### function getPreferredMode()

<a id="a1871b4c4c510098414e11299c9cf921b"></a>&#8203;

```cpp
int16_t getPreferredMode()
```

- **Return**: The current preferred network mode as an integer.

### function setPreferredMode(uint8_t)

<a id="a5f76cbbcbc824a358dc0e04738a38e16"></a>&#8203;

```cpp
bool setPreferredMode(uint8_t mode)
```

- **Parameters**:
  - **mode** The preferred network mode to set.
- 1 CAT-M
- 2 NB-IoT
- 3 CAT-M and NB-IoT
- **Return**: True if the operation was successful, false otherwise.

### function getNetworkSystemMode(bool &, int16_t &)

<a id="a559092f61fe3268296a30d7fc6ec5661"></a>&#8203;

```cpp
bool getNetworkSystemMode(bool & n, int16_t & stat)
```

- **Parameters**:
  - **n** A reference to a boolean that will be set to true if the modem is in automatic reporting mode, false otherwise.
  - **stat** A reference to an integer that will be set to the current service status. 0 if not connected.
- **Return**: True if the operation was successful, false otherwise.

### function setNetworkSystemMode(bool)

<a id="ab06db37e92c6732c55ca289e0887a54a"></a>&#8203;

```cpp
bool setNetworkSystemMode(bool n)
```

- **Parameters**:
  - **n** A boolean indicating whether to enable automatic reporting of the system mode info.
- **Return**: True if the operation was successful, false otherwise.

## Public Attributes Documentation

### variable stream

<a id="ae0822b8efe8751d6e0cd43a815fd10e8"></a>&#8203;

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

### GPS (GNSS, GLONASS) functions

#### function enableGPS()

<a id="a2e2ba379f9703e75cd9fcccbaa612b14"></a>&#8203;

```cpp
bool enableGPS()
```

- **Return**: True if the GPS module was successfully enabled, false otherwise.

#### function disableGPS()

<a id="a0a241f7bc6888f1f3029bf05a3eb7447"></a>&#8203;

```cpp
bool disableGPS()
```

- **Return**: True if the GPS module was successfully disabled, false otherwise.

#### function getGPSraw()

<a id="a72ee31b48c9c88b9e58e0990a49fc070"></a>&#8203;

```cpp
String getGPSraw()
```

- **Return**: The raw GPS data string.

#### function getGPS(float \*, float \*, float \*, float \*, int \*, int \*, float \*, int \*, int \*, int \*, int \*, int \*, int \*)

<a id="a74e228fb9ee58595c6d009a1cc1ed299"></a>&#8203;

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

#### function getGPSTime(int \*, int \*, int \*, int \*, int \*, int \*)

<a id="a80b8c15b45600f4ea898ed3a6050c0d4"></a>&#8203;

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

#### function setGNSSMode(uint8_t, bool)

<a id="a06c014af9726e678f7ca075a7861b840"></a>&#8203;

```cpp
String setGNSSMode(uint8_t mode, bool dpo)
```

- **Parameters**:
  - **mode** The GNSS mode to set.
  - **dpo** Whether to enable or disable DPO.
- **Return**: The result of the operation.

#### function getGNSSMode()

<a id="a4890bbf0e624e696509d5fb196d50b3a"></a>&#8203;

```cpp
uint8_t getGNSSMode()
```

- **Return**: The current GNSS mode.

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
GsmClient< TinyGsmSim7000SSL, TinyGsmSim7000SSLTcpConfig > * getClient(uint8_t mux)
```

The returned pointer is borrowed from the application-owned client registry. It becomes invalid if that client is destroyed, detached, or reinitialized.

- **Parameters**:
  - **mux** The zero-indexed position in the modem's socket array.
- **Return**: The registered client, or <code>nullptr</code> if the mux is invalid or no client is registered there.

#### function findFirstClient(bool)

<a id="a81c81c9e07dd8eb6f866c42cecb5390c"></a>&#8203;

```cpp
GsmClient< TinyGsmSim7000SSL, TinyGsmSim7000SSLTcpConfig > * findFirstClient(bool secure)
```

This performs only a local socket-array search and does not communicate with the modem. For dynamic-mux modems, the array contains only clients whose mux has already been assigned and registered during a connection. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching registered client, or <code>nullptr</code> if none is registered.

#### function findFirstIdleClient(bool)

<a id="aeb74dfa556c997d9e5cae77fefb62978"></a>&#8203;

```cpp
GsmClient< TinyGsmSim7000SSL, TinyGsmSim7000SSLTcpConfig > * findFirstIdleClient(bool secure)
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

### Text messaging (SMS) functions

#### function sendUSSD(const String &)

<a id="a0d0e6c715e06650381620ec1417edcfd"></a>&#8203;

```cpp
String sendUSSD(const String & code)
```

- **Parameters**:
  - **code** The USSD code to send.
- **Return**: The response from the network as a String.

#### function sendSMS(const String &, const String &)

<a id="afbbd31f4c58b16319bef3e3b9e42b5dd"></a>&#8203;

```cpp
bool sendSMS(const String & number, const String & text)
```

- **Parameters**:
  - **number** The recipient's phone number.
  - **text** The message text.
- **Return**: True if the message was successfully sent, false otherwise.

#### function sendSMS_UTF16(const char \*const, const void \*, size_t)

<a id="a430127e129d6fb41b643a0364deca94b"></a>&#8203;

```cpp
bool sendSMS_UTF16(const char *const number, const void * text, size_t len)
```

- **Parameters**:
  - **number** The recipient's phone number.
  - **text** The message text in UTF-16 encoding.
  - **len** The length of the message text.
- **Return**: True if the message was successfully sent, false otherwise.

### GSM location functions

#### function getGsmLocationRaw()

<a id="af00b039ec514996fda8e509f84c48066"></a>&#8203;

```cpp
String getGsmLocationRaw()
```

- **Return**: The raw GSM location data as a String.

#### function getGsmLocation()

<a id="a58c3f3447ffd2b0971193c01cd3b249c"></a>&#8203;

```cpp
String getGsmLocation()
```

- **Return**: The GSM location data as a String.

#### function getGsmLocationTime(int \*, int \*, int \*, int \*, int \*, int \*)

<a id="ad75df6e99b6198fa36a881747526b86b"></a>&#8203;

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

### Battery functions

#### function getBattVoltage()

<a id="af41311b4c55dea716a0ef6afd14846ac"></a>&#8203;

```cpp
int16_t getBattVoltage()
```

> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the input voltage going to the module from your main processor board, not the battery voltage of your main processor.

<!-- end alert -->

- **Return**: The battery voltage measured by the modem module, in millivolts, or -9999 if the modem didn&#x27;t respond or returned an invalid value.

#### function getBattPercent()

<a id="a349ded65e22bc04beb5dd320b58965d6"></a>&#8203;

```cpp
int8_t getBattPercent()
```

> [!NOTE]
> Unless you have a battery directly connected to your modem module, this will be the percent from the input voltage going to the module from your main processor board, not the battery percent of your main processor.

<!-- end alert -->

- **Return**: The current battery percent, or -99 if the modem does not respond or returns an invalid value.

#### function getBattChargeState()

<a id="ac2179871063de50df9e3134a049f68b0"></a>&#8203;

```cpp
int8_t getBattChargeState()
```

- **Return**: The battery charge state, or -99 if the modem does not respond or returns an invalid value.

#### function getBattStats(int8_t &, int8_t &, int16_t &)

<a id="a0aeea9308d460dcd811089c5821eada3"></a>&#8203;

```cpp
bool getBattStats(int8_t & chargeState, int8_t & percent, int16_t & milliVolts)
```

> [!NOTE]
> If a particular battery stat is not supported by the modem, it will be set to its invalid value. The return value will still indicate whether all supported stats were successfully received and valid.

<!-- end alert -->

- **Parameters**:
  - **chargeState** A reference to an int to set to the battery charge state, or -99 if unavailable, not valid, or not received.
  - **percent** A reference to an int to set to the battery percent, or -99 if unavailable, not valid, or not received.
  - **milliVolts** A reference to an int to set to the battery voltage in millivolts, or -9999 if unavailable, not valid, or not received.
- **Return**: True only if all supported battery stats were received and are valid, false if any were not returned or not valid.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
