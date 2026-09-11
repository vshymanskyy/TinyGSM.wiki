---
title: Espressif ESP32 (AT)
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
**Todo**: [todo](todo.html#_todo000006)

## Supported Public Functions

- [TinyGsmESP32](../classes/class_tiny_gsm_e_s_p32.md)
  - GSM Modem Constructor
    - [TinyGsmEspressif(Stream& stream)](../classes/class_tiny_gsm_espressif.md#a8b3e0316fc41a84b2e20ccd41767f1eb)
  - Basic functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [begin(const char* pin = nullptr)](../classes/class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)
    - [init(const char* pin = nullptr)](../classes/class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)
    - [sendAT(Args... cmd)](../classes/class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)
    - [setBaud(uint32_t baud)](../classes/class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)
    - [setDefaultBaud(uint32_t baud)](../classes/class_tiny_gsm_modem.md#ac0a4b1d359f20a7bf54667858141b591)
    - [forceModemBaud(StreamObject& at_serial, uint32_t targetBaud)](../classes/class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)
    - [testAT(uint32_t timeout_ms = 10000L)](../classes/class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)
    - [waitResponse(uint32_t timeout_ms, String& data, GsmConstStr r1 = GFP(ModemConfig::GSM_OK), GsmConstStr r2 = GFP(ModemConfig::GSM_ERROR), GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)](../classes/class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)
    - [waitResponse(uint32_t timeout_ms, GsmConstStr r1 = GFP(ModemConfig::GSM_OK), GsmConstStr r2 = GFP(ModemConfig::GSM_ERROR), GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)](../classes/class_tiny_gsm_modem.md#a5d04ca30762417cd04f0df3b620b6df7)
    - [waitResponse(GsmConstStr r1 = GFP(ModemConfig::GSM_OK), GsmConstStr r2 = GFP(ModemConfig::GSM_ERROR), GsmConstStr r3 = nullptr, GsmConstStr r4 = nullptr, GsmConstStr r5 = nullptr, GsmConstStr r6 = nullptr, GsmConstStr r7 = nullptr, GsmConstStr r8 = nullptr)](../classes/class_tiny_gsm_modem.md#ac8849ac15a91800244750682561c3938)
    - [getConfiguredModem()](../classes/class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)
    - [getModemInfo()](../classes/class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)
    - [getModemName()](../classes/class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)
    - [getModemManufacturer()](../classes/class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)
    - [getModemModel()](../classes/class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)
    - [getModemRevision()](../classes/class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)
    - [getModemSerialNumber()](../classes/class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)
    - [factoryDefault()](../classes/class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)
  - Power functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [restart(const char* pin = nullptr)](../classes/class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)
    - [radioOff()](../classes/class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)
    - [sleepEnable(bool enable = true)](../classes/class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)
    - [setPhoneFunctionality(uint8_t fun, bool reset = false)](../classes/class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)
  - Generic network functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [getRegistrationStatus()](../classes/class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)
    - [isNetworkConnected()](../classes/class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)
    - [waitForNetwork(uint32_t timeout_ms = 60000L, bool check_signal = false)](../classes/class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)
    - [getSignalQuality()](../classes/class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)
    - [getLocalIP()](../classes/class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)
    - [localIP()](../classes/class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)
  - WiFi functions ([TinyGsmWifi.tpp](../files/_tiny_gsm_wifi_8tpp.md))
    - [networkConnect(const char* ssid, const char* pwd)](../classes/class_tiny_gsm_wifi.md#afdbf9f1bbd066ebfe1733b65f1bd6571)
    - [networkDisconnect()](../classes/class_tiny_gsm_wifi.md#ad361ae16422d411d86dec9964678cb87)
  - Socket listening functions ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [maintain()](../classes/class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)
  - Secure socket layer (SSL) certificate management functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [TinyGsmSSL()](../classes/class_tiny_gsm_s_s_l.md#ae06a24650580950b89ea75fae1b69f69)
    - [TinyGsmSSL(modemType& , uint8_t = 0)](../classes/class_tiny_gsm_s_s_l.md#a24c5b913b5699149df4eecb09fce08e1)
    - [loadCertificate(const char* certificateName, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_s_s_l.md#a37576ebb1da4957d50bfdb00d7bfb5d4)
    - [loadCertificate(const String& certificateName, const String& cert, const uint16_t len)](../classes/class_tiny_gsm_s_s_l.md#a3ea18286294277366e2343218805d4a2)
    - [deleteCertificate(const String& filename)](../classes/class_tiny_gsm_s_s_l.md#a50207a925b9fa646d3f9a1656a62339c)
    - [printCertificate(const char* filename, Stream& print_stream)](../classes/class_tiny_gsm_s_s_l.md#a3d084d7193a77544042f263ea44d0153)
    - [printCertificate(const String& filename, Stream& print_stream)](../classes/class_tiny_gsm_s_s_l.md#a6f85e6dec386ba1c73184eeb2dee99b2)
    - [convertCertificate(CertificateType cert_type, const String& filename)](../classes/class_tiny_gsm_s_s_l.md#a3640a3173c6e6922da1158bfd5c64d87)
    - [convertCACertificate(const String& ca_cert_name)](../classes/class_tiny_gsm_s_s_l.md#adb2c04b1aa22588531971b67806e5163)
    - [convertClientCertificates(const String& client_cert_name, const String& client_cert_key)](../classes/class_tiny_gsm_s_s_l.md#ab48d59377e67ea59e77a7bf342670853)
    - [convertPSKandID(const String& psk, const String& pskIdent)](../classes/class_tiny_gsm_s_s_l.md#a76d4c2acca371e82249f050c1b2c56a0)
    - [convertPSKTable(const String& psk_table_name)](../classes/class_tiny_gsm_s_s_l.md#a1ec5f5078e707d69c4c0db15a830c359)
  - Secure socket layer (SSL) certificate management functions
    - [loadCACert(uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#a1f0c00b54c4de4373c8bde18a68ceb26)
    - [loadClientCert(uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#aa11bae43440dd1a66a8b3e66be7299d1)
    - [loadPrivateKey(uint8_t keyNumber, const char* key, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#ae7604633676f19a5df62baf2a499576a)
    - [loadCertificateByNumber(CertificateType cert_type, uint8_t certNumber, const char* cert, const uint16_t len)](../classes/class_tiny_gsm_e_s_p32.md#a0de17e68be2535e0f44260b9c9a6cefa)
    - [deleteCertificateByNumber(CertificateType cert_type, uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32.md#aa8351b04e2bd1e90a71f49ebc9f2b469)
    - [printCertificateByNumber(CertificateType cert_type, uint8_t certNumber, Stream& print_stream)](../classes/class_tiny_gsm_e_s_p32.md#a9592eb4dfee250d6d8feb7b59d422136)
  - NTP server functions ([TinyGsmNTP.tpp](../files/_tiny_gsm_n_t_p_8tpp.md))
    - [NTPServerSync(const char* server =](../classes/class_tiny_gsm_n_t_p.md#a72a863af36cd16f7f0211b1f1f5105e8)pool.ntp.org&quot;, int TimeZone = 0)&quot;
    - [NTPServerSync(const String& server, int TimeZone = 0)](../classes/class_tiny_gsm_n_t_p.md#a8a9738236ba9b847613a48bac8c88bc4)
    - [waitForTimeSync(uint16_t timeout_s = 120)](../classes/class_tiny_gsm_n_t_p.md#a50d239cdcd408a6448ab1e5e1b24504a)
  - Time functions ([TinyGsmTime.tpp](../files/_tiny_gsm_time_8tpp.md))
    - [getGSMDateTime(TinyGSMDateTimeFormat format)](../classes/class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)
    - [getNetworkTime(int* year, int* month, int* day, int* hour, int* minute, int* second, float* timezone)](../classes/class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)
    - [getNetworkEpoch(TinyGSM_EpochStart epoch = TinyGSM_EpochStart::UNIX)](../classes/class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)
  - Time functions
    - [setTimeZone(int8_t timezone, bool enable_sync = true)](../classes/class_tiny_gsm_e_s_p32.md#a175beb3d365396e994c5941c44ab1a7d)
    - [setTimeSyncInterval(uint16_t seconds)](../classes/class_tiny_gsm_e_s_p32.md#ac87ef12f3de5c30e9e211aa1b500587e)
  - Utilities ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [streamWrite(T last)](../classes/class_tiny_gsm_modem.md#aa03b38efd4eb8437c9e5ed92aac89742)
    - [streamWrite(T head, Args... tail)](../classes/class_tiny_gsm_modem.md#a6f0a60b7020372ab7e7605f90d5eb2a5)
    - [streamClear()](../classes/class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)
    - [streamDump(int16_t expected_len)](../classes/class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)
- [GsmClientESP32](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md)
  - Arduino Client interface ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [connect(const char* host, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a)
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](../classes/class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](../classes/class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop(uint32_t maxWaitMs)](../classes/class_gsm_client.md#a138ad35447383cc62d99c037743e4210)
    - [stop()](../classes/class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](../classes/class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](../classes/class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](../classes/class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](../classes/class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](../classes/class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](../classes/class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
  - Extended Client API ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](../classes/class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](../classes/class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [beginWrite(uint16_t size)](../classes/class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)
    - [endWrite(uint16_t expected_size = 0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmClientSecureESP32](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md)
  - Client constructors and initialization
    - [GsmClientSecureESP32()](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#abc217079a648fa5283f69445b3dbc6f5)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux = 0)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad017f7146fdafa7fa842c52e95cfcaeb)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, SSLAuthMode sslAuthMode, SSLVersion sslVersion = SSLVersion::TLS1_2, const char* CAcertName = nullptr, const char* clientCertName = nullptr, const char* clientKeyName = nullptr)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ae5adc7740fd371c6e74be335f8eb8bf9)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux, SSLAuthMode sslAuthMode, SSLVersion sslVersion = SSLVersion::TLS1_2, const char* CAcertName = nullptr, const char* clientCertName = nullptr, const char* clientKeyName = nullptr)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a7e4f2e8e5e55ab6e51b24aa1382869c5)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, const char* pskIdent, const char* psKey, SSLVersion sslVersion = SSLVersion::TLS1_2)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#aaa6f2deb1a507a148dfa24860af5701b)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux, const char* pskIdent, const char* psKey, SSLVersion sslVersion = SSLVersion::TLS1_2)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad1719156f556246f8077e5ae50c5e3d9)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, const char* pskTableName, SSLVersion sslVersion = SSLVersion::TLS1_2)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a2818083ed374a61679b62fc97a2c3a82)
    - [GsmClientSecureESP32(TinyGsmESP32& modem, uint8_t mux, const char* pskTableName, SSLVersion sslVersion = SSLVersion::TLS1_2)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad0d0c1bcdac0bc19397606f83a2e3513)
  - Client SSL configuration functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setSSLContextIndex(uint8_t sslCtxIndex)](../classes/class_gsm_secure_client.md#a2bc46f89e3e2e15ddaf137a760e51e61)
    - [setSSLAuthMode(SSLAuthMode mode)](../classes/class_gsm_secure_client.md#a4b46715fbe03e7814302861c720ab022)
    - [setSSLVersion(SSLVersion version)](../classes/class_gsm_secure_client.md#a90fa586822a2848ef1c0799b5f86a72d)
  - Arduino Client interface ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [connect(const char* host, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a)
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](../classes/class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](../classes/class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](../classes/class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop(uint32_t maxWaitMs)](../classes/class_gsm_client.md#a138ad35447383cc62d99c037743e4210)
    - [stop()](../classes/class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](../classes/class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](../classes/class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](../classes/class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](../classes/class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](../classes/class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](../classes/class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](../classes/class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
  - Client certificate assignment functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setCACertName(const char* CAcertName)](../classes/class_gsm_secure_client.md#a6e4efbb501cc444aa5533ac83e818660)
    - [setCACertName(const String& CAcertName)](../classes/class_gsm_secure_client.md#a9c531872f5eea9ebb7d7242480af40e8)
    - [setClientCertName(const char* clientCertName)](../classes/class_gsm_secure_client.md#ad748837d7cbd8094d19bf0db83d8c250)
    - [setClientCertName(const String& clientCertName)](../classes/class_gsm_secure_client.md#a409325e292e26ca63477c9fb5a7012ce)
    - [setPrivateKeyName(const char* clientKeyName)](../classes/class_gsm_secure_client.md#a9c94b672781edf4f0ffbb474825ffa99)
    - [setPrivateKeyName(const String& clientKeyName)](../classes/class_gsm_secure_client.md#ad9aa73781d1ce7022242b4eda36a0c27)
  - Client PSK assignment functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setPSKTableName(const char* pskTableName)](../classes/class_gsm_secure_client.md#a64c8288ba08845f36933f2b551346d59)
    - [setPSKTableName(const String& pskTableName)](../classes/class_gsm_secure_client.md#ada834301f0221d06538c70cbd84f378b)
    - [setPreSharedKey(const char* pskIdent, const char* psKey)](../classes/class_gsm_secure_client.md#aed7d395100a2c79405bb1aa75fea7b14)
    - [setPreSharedKey(const String& pskIdent, const String& psKey)](../classes/class_gsm_secure_client.md#abba6fff24f0aa3d7e350a5d412c4906e)
  - Extended Client API ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](../classes/class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](../classes/class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [beginWrite(uint16_t size)](../classes/class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)
    - [endWrite(uint16_t expected_size = 0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
  - Client certificate assignment functions
    - [setCACertificateNumber(uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#acce1cac0b6c1a928683c61b420591daa)
    - [setClientCertificateNumber(uint8_t certNumber)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a0d73c16880bfa94ea0cfb44b6b2b112f)
    - [setPrivateKeyNumber(uint8_t keyNumber)](../classes/class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a8b901f73d61a7ef18260809b7cb5a016)

## Classes

|                | Name           |
| -------------- | -------------- |
| struct | **TinyGsmESP32ModemConfig** <br>Basic modem configurations for the ESP32. |
| struct | **TinyGsmESP32TcpConfig** <br>TCP behavior and limits for the ESP32. |
| class | **TinyGsmESP32** <br>Class for the Espressif ESP32 modem, which is a Wi-Fi module with SSL support. |
| class | **TinyGsmESP32::GsmClientESP32** <br>Inner client. |
| class | **TinyGsmESP32::GsmClientSecureESP32** <br>Inner secure client. |

## Types

|                | Name           |
| -------------- | -------------- |
| enum class | [ESP32RegStatus](#gad66900239d14bfe89e92613a9c678db9) { REG_UNINITIALIZED = 0, REG_UNREGISTERED = 1, REG_OK = 2, REG_CONNECTING = 3, REG_DISCONNECTING = 4, REG_UNKNOWN = 5 } <br>State: current Wi-Fi state. |
### ESP32RegStatus
<a id="gad66900239d14bfe89e92613a9c678db9"></a>

| Enumerator | Value | Description |
| ---------- | ----- | ----------- |
| <a id="ggad66900239d14bfe89e92613a9c678db9aa7d35bd6c3ed36753cd80c453a6d5d80"></a>REG_UNINITIALIZED | 0 | ESP32 station has not started any Wi-Fi connection. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a32defd45dbfe90deba90d0f975bf987b"></a>REG_UNREGISTERED | 1 | ESP32 station has connected to an AP, but does not get an IPv4 address yet. |
| <a id="ggad66900239d14bfe89e92613a9c678db9aa07e5d3f0f844e1d9cf98a0663b3d806"></a>REG_OK | 2 | ESP32 station has connected to an AP, and got an IPv4 address. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a5c1a849dfdf8f70c9184e229021814eb"></a>REG_CONNECTING | 3 | ESP32 station is in Wi-Fi connecting or reconnecting state. |
| <a id="ggad66900239d14bfe89e92613a9c678db9a448da26772448d99a8aa1c272b765ae0"></a>REG_DISCONNECTING | 4 | ESP32 station is in Wi-Fi disconnected state. |
| <a id="ggad66900239d14bfe89e92613a9c678db9acba457ae7d1a3cca36b7aaf20b3eea56"></a>REG_UNKNOWN | 5 | ESP32 station is in an unknown state. |


-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
