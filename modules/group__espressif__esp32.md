---
title: "Espressif ESP32 (AT)"
description: "Manufacturer: Espressif. Models: ESP32 (AT firmware, version \u003e= 3.2.0.0)."
id: "group__espressif__esp32"
kind: "group"
project: "TinyGSM"
version: "0.12.0"
generated_at: "2026-10-26"
---

# Espressif ESP32 (AT) (group)

**Module:** **[Supported Modules](group__group__supported__modules.html)** **/** **[Espressif AT](group__espressif__at.html)** **/** **[Espressif ESP32 (AT)](group__espressif__esp32.html)**
Manufacturer: Espressif. Models: ESP32 (AT firmware, version >= 3.2.0.0).

## Connection Information

- Combined TCP/SSL sockets:
  - 5
  - Using more than 1 SSL socket at a time may cause the module to crash.
- SSL contexts:
  - 2
- Socket Buffering:
  - The modem has an internal buffer for incoming data.
- Socket Numbering:
  - The modem respects user-specified multiplexing channel numbers/identifiers for socket connections.

**Todo**: [todo](todo.html#_todo000007)

## Supported Public Functions

- [TinyGsmESP32](../classes/class_tiny_gsm_e_s_p32.md)
  - GSM Modem Constructor
    - [TinyGsmESP32(Stream& stream)](../classes/class_tiny_gsm_e_s_p32.md#a255c255283325e236ac3b7b07633e949)
  - Basic functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [begin(const char* pin=nullptr)](../classes/class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)
    - [init(const char* pin=nullptr)](../classes/class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)
    - [sendAT(Args... cmd)](../classes/class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)
    - [setBaud(uint32_t baud)](../classes/class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)
    - [setDefaultBaud(uint32_t baud)](../classes/class_tiny_gsm_modem.md#ac0a4b1d359f20a7bf54667858141b591)
    - [forceModemBaud(StreamObject& at_serial, uint32_t targetBaud)](../classes/class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)
    - [testAT(uint32_t timeout_ms=10000L)](../classes/class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)
    - [waitResponse(uint32_t timeout_ms, String& data, GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](../classes/class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)
    - [waitResponse(uint32_t timeout_ms, GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](../classes/class_tiny_gsm_modem.md#a5d04ca30762417cd04f0df3b620b6df7)
    - [waitResponse(GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](../classes/class_tiny_gsm_modem.md#ac8849ac15a91800244750682561c3938)
    - [getConfiguredModem()](../classes/class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)
    - [getModemInfo()](../classes/class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)
    - [getModemName()](../classes/class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)
    - [getModemManufacturer()](../classes/class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)
    - [getModemModel()](../classes/class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)
    - [getModemRevision()](../classes/class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)
    - [getModemSerialNumber()](../classes/class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)
    - [factoryDefault()](../classes/class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)
  - Power functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [restart(const char* pin=nullptr)](../classes/class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)
    - [radioOff()](../classes/class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)
    - [sleepEnable(bool enable=true)](../classes/class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)
    - [setPhoneFunctionality(uint8_t fun, bool reset=false)](../classes/class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)
  - Generic network functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [getRegistrationStatus()](../classes/class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)
    - [isNetworkConnected()](../classes/class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)
    - [waitForNetwork(uint32_t timeout_ms=60000L, bool check_signal=false)](../classes/class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)
    - [getSignalQuality()](../classes/class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)
    - [getLocalIP()](../classes/class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)
    - [localIP()](../classes/class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)
  - WiFi functions ([TinyGsmWifi.tpp](../files/_tiny_gsm_wifi_8tpp.md))
    - [networkConnect(const char* ssid, const char* pwd)](../classes/class_tiny_gsm_wifi.md#afdbf9f1bbd066ebfe1733b65f1bd6571)
    - [networkDisconnect()](../classes/class_tiny_gsm_wifi.md#ad361ae16422d411d86dec9964678cb87)
  - Socket listening functions ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [maintain()](../classes/class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)
  - Secure socket layer (SSL) certificate management functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [loadCertificate(const char* certificateName, GsmConstStr cert, const uint16_t len)](../classes/class_tiny_gsm_s_s_l.md#afa8ff0e3881bb5b025cb6daf2b4efa02)
    - [printCertificate(const char* filename, Stream& print_stream)](../classes/class_tiny_gsm_s_s_l.md#aef557d4519efee86cc40853b0b81d2cf)
    - [printCertificate(const String& filename, Stream& print_stream)](../classes/class_tiny_gsm_s_s_l.md#a8794589c2c1adf521e482d717b30aef7)
  - Secure socket layer (SSL) certificate management functions
    - [loadCACert(uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#a1f0c00b54c4de4373c8bde18a68ceb26)
    - [loadClientCert(uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#aa11bae43440dd1a66a8b3e66be7299d1)
    - [loadPrivateKey(uint8_t keyNumber, const char* key, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#ae7604633676f19a5df62baf2a499576a)
    - [loadCertificateByNumber(CertificateType cert_type, uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#a0de17e68be2535e0f44260b9c9a6cefa)
    - [loadCertificateByNumber(CertificateType cert_type, uint8_t certNumber, GsmConstStr cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#a0de17e68be2535e0f44260b9c9a6cefa)
    - [deleteCertificateByNumber(CertificateType cert_type, uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32.md#aa8351b04e2bd1e90a71f49ebc9f2b469)
    - [printCertificateByNumber(CertificateType cert_type, uint8_t certNumber, Stream& print_stream)](../classes/class_tiny_gsm_e_s_p32.md#a9592eb4dfee250d6d8feb7b59d422136)
  - NTP server functions ([TinyGsmNTP.tpp](../files/_tiny_gsm_n_t_p_8tpp.md))
    - [NTPServerSync(const char* server=](../classes/class_tiny_gsm_n_t_p.md#a72a863af36cd16f7f0211b1f1f5105e8)pool.ntp.org&quot;, int TimeZone=0)&quot;
    - [NTPServerSync(const String& server, int TimeZone=0)](../classes/class_tiny_gsm_n_t_p.md#a8a9738236ba9b847613a48bac8c88bc4)
    - [waitForTimeSync(uint16_t timeout_s=120)](../classes/class_tiny_gsm_n_t_p.md#a50d239cdcd408a6448ab1e5e1b24504a)
  - Time functions ([TinyGsmTime.tpp](../files/_tiny_gsm_time_8tpp.md))
    - [getGSMDateTime(TinyGSMDateTimeFormat format)](../classes/class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)
    - [getNetworkTime(int* year, int* month, int* day, int* hour, int* minute, int* second, float* timezone)](../classes/class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)
    - [getNetworkEpoch(TinyGSM_EpochStart epoch=TinyGSM_EpochStart::UNIX)](../classes/class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)
  - Time functions
    - [setTimeZone(int8_t timezone, bool enable_sync=true)](../classes/class_tiny_gsm_e_s_p32.md#a175beb3d365396e994c5941c44ab1a7d)
    - [setTimeSyncInterval(uint16_t seconds)](../classes/class_tiny_gsm_e_s_p32.md#ac87ef12f3de5c30e9e211aa1b500587e)
  - Utilities ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [streamPrint(T last)](../classes/class_tiny_gsm_modem.md#a03866a35c711956553c8acf7fd84aed4)
    - [streamPrint(T head, Args... tail)](../classes/class_tiny_gsm_modem.md#a571ab0adb68e9ccf086d93d13f8fa9f3)
    - [streamWrite(const char* data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamWrite(GsmConstStr data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamClear()](../classes/class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)
    - [streamDump(int16_t expected_len)](../classes/class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)
- [GsmClientESP32](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md)
  - Client constructors and initialization
    - [GsmClientESP32()](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#a171633b311b79c639458cc346bb49f98)
    - [GsmClientESP32(TinyGsmESP32& modem, uint8_t mux=0)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#a701a0e8de3a46d34d771465020878510)
    - [init(TinyGsmESP32* modem, uint8_t mux=0)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#a3dc3734e65a27388116c54598143ea31)
  - Arduino Client interface ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [connect(const char* host, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a)
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](../classes/class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](../classes/class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop()](../classes/class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](../classes/class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](../classes/class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](../classes/class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](../classes/class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](../classes/class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](../classes/class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
  - Arduino Client interface
    - [stop(uint32_t maxWaitMs)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#aa946e604e204c5b18fee5d8a32937413)
  - Extended Client API ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](../classes/class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](../classes/class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [beginWrite(uint16_t size)](../classes/class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)
    - [endWrite(uint16_t expected_size=0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmClientSecureESP32](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md)
  - Secure client constructors and initialization ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [GsmClientSecureESP32()](../classes/class_gsm_secure_client.md)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux=0)](../classes/class_gsm_secure_client.md)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux, uint8_t sslCtxIndex)](../classes/class_gsm_secure_client.md)
  - Secure client constructors and initialization
    - [GsmClientSecureESP32()](../classes/class_gsm_client.md)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux=0)](../classes/class_gsm_client.md)
    - [init(TinyGsmESP32* modem, uint8_t mux=0)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
  - Secure client constructors and initialization ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [init(TinyGsmESP32* modem, uint8_t mux)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
  - Arduino Client interface ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [connect(const char* host, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a)
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](../classes/class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](../classes/class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop()](../classes/class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](../classes/class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](../classes/class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](../classes/class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](../classes/class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](../classes/class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](../classes/class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
  - Arduino Client interface
    - [stop(uint32_t maxWaitMs)](../classes/class_gsm_client.md#a138ad35447383cc62d99c037743e4210)
  - Secure client configuration ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setSSLContextIndex(uint8_t sslCtxIndex)](../classes/class_gsm_secure_client.md#a146822537a5ba062b71c5c87b8864440)
  - Extended Client API ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](../classes/class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](../classes/class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [beginWrite(uint16_t size)](../classes/class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)
    - [endWrite(uint16_t expected_size=0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmSecureContextESP32](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md)
  - Secure context constructors and initialization ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [GsmSecureContextESP32()](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, uint8_t contextIndex=TINY_GSM_DEFAULT_SSL_CTX)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, int contextIndex)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, SSLAuthMode sslAuthMode, SSLVersion sslVersion=SSLVersion::TLS1_2, const char* CAcertName=nullptr, const char* clientCertName=nullptr, const char* clientKeyName=nullptr)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, uint8_t contextIndex, SSLAuthMode sslAuthMode, SSLVersion sslVersion=SSLVersion::TLS1_2, const char* CAcertName=nullptr, const char* clientCertName=nullptr, const char* clientKeyName=nullptr)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, const char* pskIdent, const char* psKey, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, uint8_t contextIndex, const char* pskIdent, const char* psKey, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, uint8_t contextIndex, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextESP32(TinyGsmESP32& modem, int contextIndex, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [init(TinyGsmESP32* modem, uint8_t contextIndex=TINY_GSM_DEFAULT_SSL_CTX)](../classes/class_gsm_secure_context.md#a8fed605792bff749384631b9eee780f7)
    - [isAttached()](../classes/class_gsm_secure_context.md#a9dc81138f8352b3d99ac71ca2e37be75)
    - [getSSLContextIndex()](../classes/class_gsm_secure_context.md#ab51b6e334d3bd90ebd5484a051e50371)
  - Secure context configuration functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setSSLAuthMode(SSLAuthMode mode)](../classes/class_gsm_secure_context.md#a83dfa7bb8b4a87131efa413e736fb0b7)
    - [setSSLVersion(SSLVersion version)](../classes/class_gsm_secure_context.md#a908d057993bfe10242450841b4fbaf41)
  - Secure context certificate assignment functions
    - [setCACertName(const char* CAcertName)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#a35b9a4a758fccc63998fbf8fbfd5e400)
    - [setCACertName(const String& CAcertName)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#a66d32ea011cbc299238c587b0d37b7e8)
    - [setClientCredentials(const char* clientCertName, const char* clientKeyName)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#a5927c01480ae2032700b57fa9903eeeb)
    - [setClientCredentials(const String& clientCertName, const String& clientKeyName)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#a513b380739a3140e36ef449c5039e47f)
    - [setCACertificateNumber(uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#afaa2424f0ddf603907db2ee91411e6ce)
    - [setClientCredentialNumber(uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.md#a5e5ffc8996c6d33a770af072b0eb45b5)
  - Secure context PSK assignment functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setPSKTableName(const char* pskTableName)](../classes/class_gsm_secure_context.md#a8ebb32a5e43f68c78d870d0292296503)
    - [setPSKTableName(const String& pskTableName)](../classes/class_gsm_secure_context.md#a1c6ab7ee6482ea3eb205c4390e76ebe6)
    - [setPreSharedKey(const char* pskIdent, const char* psKey)](../classes/class_gsm_secure_context.md#ac352727e01f6988e25f5ffc740a0c4ce)
    - [setPreSharedKey(const String& pskIdent, const String& psKey)](../classes/class_gsm_secure_context.md#ab18a08cdd05b57ba0b62c9032a046a17)

## Classes

| | Name |
| --- | --- |
| struct | **TinyGsmESP32ModemConfig** |
| struct | **TinyGsmESP32TcpConfig** |
| struct | **TinyGsmESP32SslConfig** |
| class | **TinyGsmESP32** |
| class | **TinyGsmESP32::GsmClientESP32** |
| class | **TinyGsmESP32::GsmClientSecureESP32** |
| class | **TinyGsmESP32::GsmSecureContextESP32** |

## Types

| | Name |
| --- | --- |
| enum class | [ESP32RegStatus](#gad66900239d14bfe89e92613a9c678db9) { REG_UNINITIALIZED = 0, REG_UNREGISTERED = 1, REG_OK = 2, REG_CONNECTING = 3, REG_DISCONNECTING = 4, REG_UNKNOWN = 5 }<br>State: current Wi-Fi state. |

### ESP32RegStatus

<a id="gad66900239d14bfe89e92613a9c678db9"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="ggad66900239d14bfe89e92613a9c678db9aa7d35bd6c3ed36753cd80c453a6d5d80"></a>&#8203;REG_UNINITIALIZED | 0 | ESP32 station has not started any Wi-Fi connection. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a32defd45dbfe90deba90d0f975bf987b"></a>&#8203;REG_UNREGISTERED | 1 | ESP32 station has connected to an AP, but does not get an IPv4 address yet. |
| <a id="ggad66900239d14bfe89e92613a9c678db9aa07e5d3f0f844e1d9cf98a0663b3d806"></a>&#8203;REG_OK | 2 | ESP32 station has connected to an AP, and got an IPv4 address. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a5c1a849dfdf8f70c9184e229021814eb"></a>&#8203;REG_CONNECTING | 3 | ESP32 station is in Wi-Fi connecting or reconnecting state. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a448da26772448d99a8aa1c272b765ae0"></a>&#8203;REG_DISCONNECTING | 4 | ESP32 station is in Wi-Fi disconnected state. |
| <a id="ggad66900239d14bfe89e92613a9c678db9acba457ae7d1a3cca36b7aaf20b3eea56"></a>&#8203;REG_UNKNOWN | 5 | ESP32 station is in an unknown state. |

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
