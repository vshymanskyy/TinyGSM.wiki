---
title: "SIMCom SIM7500, SIM7600, SIM7800"
description: "Manufacturer: SIMCom. Models: SIM7500, SIM7600, SIM7800."
id: "group__simcom__sim7600"
kind: "group"
project: "TinyGSM"
version: "0.12.0"
generated_at: "2026-10-26"
---

# SIMCom SIM7500, SIM7600, SIM7800 (group)

**Module:** **[Supported Modules](group__group__supported__modules.html)** **/** **[SIMCom](group__group__simcom.html)** **/** **[SIMCom SIM7500, SIM7600, SIM7800](group__simcom__sim7600.html)**
Manufacturer: SIMCom. Models: SIM7500, SIM7600, SIM7800.

## Connection Information

- TCP sockets:
  - 10
- SSL sockets:
  - 2
- SSL contexts:
  - 10
- Socket Buffering:
  - The modem has an internal buffer for incoming data.
- Socket Numbering:
  - The modem respects user-specified multiplexing channel numbers/identifiers for socket connections.

**Todo**: [todo](todo.html#_todo000017)

## Supported Public Functions

- [TinyGsmSim7600](../classes/class_tiny_gsm_sim7600.md)
  - GSM Modem Constructor
    - [TinyGsmSim7600(Stream& stream)](../classes/class_tiny_gsm_sim7600.md#ab5ae96b7b03a77765801e8bfdb396ae3)
  - Basic functions ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [begin(const char* pin=nullptr)](../classes/class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)
    - [init(const char* pin=nullptr)](../classes/class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)
    - [sendAT(Args... cmd)](../classes/class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)
    - [setBaud(uint32_t baud)](../classes/class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)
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
    - [powerOff()](../classes/class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)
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
  - Network mode / type / technology functions
    - [getNetworkModes()](../classes/class_tiny_gsm_sim7600.md#a0307a13a0902ac3809de86a3bcc9e091)
    - [getNetworkMode()](../classes/class_tiny_gsm_sim7600.md#a361be1f6ed9c4ac9b4168dd0b186dea2)
    - [setNetworkMode(uint8_t mode)](../classes/class_tiny_gsm_sim7600.md#a29ae7e546a6ccb277e9ff29ba1409512)
    - [getNetworkSystemMode(bool& n, int16_t& stat)](../classes/class_tiny_gsm_sim7600.md#ae08bdc209201ce568926c528c571eadd)
  - SIM card functions ([TinyGsmCellularData.tpp](../files/_tiny_gsm_cellular_data_8tpp.md))
    - [simUnlock(const char* pin)](../classes/class_tiny_gsm_cellular_data.md#a46b40b70163ca37dd1883f6e1bec7272)
    - [getSimCCID()](../classes/class_tiny_gsm_cellular_data.md#a2394167c2b2c642ace167c119c3deeb4)
    - [getIMEI()](../classes/class_tiny_gsm_cellular_data.md#a3f0b243a229a2aff6734338079d2e4e0)
    - [getIMSI()](../classes/class_tiny_gsm_cellular_data.md#a347b32fc42b5e83a9de8c1aed89f2b8f)
    - [getSimStatus(uint32_t timeout_ms=10000L)](../classes/class_tiny_gsm_cellular_data.md#aa8dce718093a53a8be05dd75958f721b)
  - Cellular data functions ([TinyGsmCellularData.tpp](../files/_tiny_gsm_cellular_data_8tpp.md))
    - [dataConnect(const char* apn, const char* user=nullptr, const char* pwd=nullptr)](../classes/class_tiny_gsm_cellular_data.md#a3f5c815c342ec843815275714f49ea38)
    - [dataDisconnect()](../classes/class_tiny_gsm_cellular_data.md#a9cd2d7200cca08f6c77c5d0d7ad23297)
    - [isDataConnected()](../classes/class_tiny_gsm_cellular_data.md#a1986a60dd0359e7f7fcc00714bb7b596)
    - [gprsConnect(const char* apn, const char* user=nullptr, const char* pwd=nullptr)](../classes/class_tiny_gsm_cellular_data.md#a5e70cb2c0089d90785b4fbacad7d9cc6)
    - [gprsDisconnect()](../classes/class_tiny_gsm_cellular_data.md#a9d9449ead109f7cd29c1f1a51b05262c)
    - [isGprsConnected()](../classes/class_tiny_gsm_cellular_data.md#a5320772696eee50a92607c08aeffe4f5)
    - [getOperator()](../classes/class_tiny_gsm_cellular_data.md#a9f2024e87d6ee10f9ba63ba2d3803d83)
    - [getProvider()](../classes/class_tiny_gsm_cellular_data.md#a24b68e67990b72c3f27e2878ef4c6c36)
  - Socket listening functions ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [maintain()](../classes/class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)
  - Secure socket layer (SSL) certificate management functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [loadCertificate(const char* certificateName, GsmConstStr cert, const uint16_t len)](../classes/class_tiny_gsm_s_s_l.md#afa8ff0e3881bb5b025cb6daf2b4efa02)
  - SSL context functions
    - [configureSSLContext(uint8_t context_id, SSLAuthMode sslAuthMode, SSLVersion sslVersion, const char* CAcertName, const char* clientCertName, const char* clientKeyName)](../classes/class_tiny_gsm_sim7600.md#a7386e24aa137118408e1490be9f6b524)
    - [configureSSLContext(uint8_t context_id)](../classes/class_tiny_gsm_sim7600.md#a61e08736f1a288f95a0aa22c776b6980)
    - [linkSSLContext(uint8_t mux, uint8_t context_id)](../classes/class_tiny_gsm_sim7600.md#a2428cfb9b3e1d864bafe724cd2a0cb2c)
  - Phone call functions ([TinyGsmCalling.tpp](../files/_tiny_gsm_calling_8tpp.md))
    - [callAnswer()](../classes/class_tiny_gsm_calling.md#a6b4a239a88045684c75450ba1fed7357)
    - [callNumber(const String& number)](../classes/class_tiny_gsm_calling.md#ac37617522cec7757a026ff4afde827e2)
    - [callHangup()](../classes/class_tiny_gsm_calling.md#ad526aeba6fa6c5cadfc62bf0be261cb7)
    - [dtmfSend(char cmd, int duration_ms=100)](../classes/class_tiny_gsm_calling.md#a8bcc2a98729f0c4fe2b4a67d1a1e3cfc)
  - Text messaging (SMS) functions ([TinyGsmSMS.tpp](../files/_tiny_gsm_s_m_s_8tpp.md))
    - [sendUSSD(const String& code)](../classes/class_tiny_gsm_s_m_s.md#a0d0e6c715e06650381620ec1417edcfd)
    - [sendSMS(const String& number, const String& text)](../classes/class_tiny_gsm_s_m_s.md#afbbd31f4c58b16319bef3e3b9e42b5dd)
    - [sendSMS_UTF16(const char* const number, const void* text, size_t len)](../classes/class_tiny_gsm_s_m_s.md#a430127e129d6fb41b643a0364deca94b)
  - GSM location functions ([TinyGsmGSMLocation.tpp](../files/_tiny_gsm_g_s_m_location_8tpp.md))
    - [getGsmLocationRaw()](../classes/class_tiny_gsm_g_s_m_location.md#af00b039ec514996fda8e509f84c48066)
    - [getGsmLocation()](../classes/class_tiny_gsm_g_s_m_location.md#a58c3f3447ffd2b0971193c01cd3b249c)
    - [getGsmLocation(float* lat, float* lon, float* accuracy=0, int* year=0, int* month=0, int* day=0, int* hour=0, int* minute=0, int* second=0)](../classes/class_tiny_gsm_g_s_m_location.md#afbf9f143d98c93d4c19e18655ce51d6d)
    - [getGsmLocationTime(int* year, int* month, int* day, int* hour, int* minute, int* second)](../classes/class_tiny_gsm_g_s_m_location.md#ad75df6e99b6198fa36a881747526b86b)
  - GPS (GNSS, GLONASS) functions ([TinyGsmGPS.tpp](../files/_tiny_gsm_g_p_s_8tpp.md))
    - [enableGPS()](../classes/class_tiny_gsm_g_p_s.md#a2e2ba379f9703e75cd9fcccbaa612b14)
    - [disableGPS()](../classes/class_tiny_gsm_g_p_s.md#a0a241f7bc6888f1f3029bf05a3eb7447)
    - [getGPSraw()](../classes/class_tiny_gsm_g_p_s.md#a72ee31b48c9c88b9e58e0990a49fc070)
    - [getGPS(float* lat, float* lon, float* speed=0, float* alt=0, int* vsat=0, int* usat=0, float* accuracy=0, int* year=0, int* month=0, int* day=0, int* hour=0, int* minute=0, int* second=0)](../classes/class_tiny_gsm_g_p_s.md#a74e228fb9ee58595c6d009a1cc1ed299)
    - [getGPSTime(int* year, int* month, int* day, int* hour, int* minute, int* second)](../classes/class_tiny_gsm_g_p_s.md#a80b8c15b45600f4ea898ed3a6050c0d4)
    - [setGNSSMode(uint8_t mode, bool dpo)](../classes/class_tiny_gsm_g_p_s.md#a06c014af9726e678f7ca075a7861b840)
    - [getGNSSMode()](../classes/class_tiny_gsm_g_p_s.md#a4890bbf0e624e696509d5fb196d50b3a)
  - NTP server functions ([TinyGsmNTP.tpp](../files/_tiny_gsm_n_t_p_8tpp.md))
    - [NTPServerSync(const char* server=](../classes/class_tiny_gsm_n_t_p.md#a72a863af36cd16f7f0211b1f1f5105e8)pool.ntp.org&quot;, int TimeZone=0)&quot;
    - [NTPServerSync(const String& server, int TimeZone=0)](../classes/class_tiny_gsm_n_t_p.md#a8a9738236ba9b847613a48bac8c88bc4)
    - [waitForTimeSync(uint16_t timeout_s=120)](../classes/class_tiny_gsm_n_t_p.md#a50d239cdcd408a6448ab1e5e1b24504a)
  - Time functions ([TinyGsmTime.tpp](../files/_tiny_gsm_time_8tpp.md))
    - [getGSMDateTime(TinyGSMDateTimeFormat format)](../classes/class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)
    - [getNetworkTime(int* year, int* month, int* day, int* hour, int* minute, int* second, float* timezone)](../classes/class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)
    - [getNetworkEpoch(TinyGSM_EpochStart epoch=TinyGSM_EpochStart::UNIX)](../classes/class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)
  - Battery functions ([TinyGsmBattery.tpp](../files/_tiny_gsm_battery_8tpp.md))
    - [getBattVoltage()](../classes/class_tiny_gsm_battery.md#af41311b4c55dea716a0ef6afd14846ac)
    - [getBattStats(int8_t& chargeState, int8_t& percent, int16_t& milliVolts)](../classes/class_tiny_gsm_battery.md#a0aeea9308d460dcd811089c5821eada3)
  - Temperature functions ([TinyGsmTemperature.tpp](../files/_tiny_gsm_temperature_8tpp.md))
    - [getTemperature()](../classes/class_tiny_gsm_temperature.md#aab76cfbab3183877b3fa4f005cdbc394)
  - Utilities ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [streamPrint(T last)](../classes/class_tiny_gsm_modem.md#a03866a35c711956553c8acf7fd84aed4)
    - [streamPrint(T head, Args... tail)](../classes/class_tiny_gsm_modem.md#a571ab0adb68e9ccf086d93d13f8fa9f3)
    - [streamWrite(const char* data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamWrite(GsmConstStr data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamClear()](../classes/class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)
    - [streamDump(int16_t expected_len)](../classes/class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)
- [GsmClientSim7600](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_sim7600.md)
  - Client constructors and initialization
    - [GsmClientSim7600()](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_sim7600.md#a7e89c0c9efe02991bba0321aa4d2c424)
    - [GsmClientSim7600(TinyGsmSim7600& modem, uint8_t mux=0)](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_sim7600.md#a4a2466964432725576db57afa6abde8e)
    - [init(TinyGsmSim7600* modem, uint8_t mux=0)](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_sim7600.md#ade674226be9678a211b0ace962770c56)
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
    - [endWrite(uint16_t expected_size=0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmClientSecureSim7600](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_secure_sim7600.md)
  - Secure client constructors and initialization ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [GsmClientSecureSim7600()](../classes/class_gsm_secure_client.md)
    - [GsmClientSecureSim7600(TinyGsmSim7600& modem, uint8_t mux=0)](../classes/class_gsm_secure_client.md)
    - [GsmClientSecureSim7600(TinyGsmSim7600& modem, uint8_t mux, uint8_t sslCtxIndex)](../classes/class_gsm_secure_client.md)
  - Secure client constructors and initialization
    - [GsmClientSecureSim7600()](../classes/class_gsm_client.md)
    - [GsmClientSecureSim7600(TinyGsmSim7600& modem, uint8_t mux=0)](../classes/class_gsm_client.md)
    - [init(TinyGsmSim7600* modem, uint8_t mux=0)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
  - Secure client constructors and initialization ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [init(TinyGsmSim7600* modem, uint8_t mux)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
  - Arduino Client interface
    - [connect(const char* host, uint16_t port, int timeout_s)](../classes/class_tiny_gsm_sim7600_1_1_gsm_client_sim7600.md#a9a6aa7a1d443cee02102e4696079abd4)
  - Arduino Client interface ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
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
  - Secure client configuration ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setSSLContextIndex(uint8_t sslCtxIndex)](../classes/class_gsm_secure_client.md#a146822537a5ba062b71c5c87b8864440)
  - Extended Client API ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](../classes/class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](../classes/class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [beginWrite(uint16_t size)](../classes/class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)
    - [endWrite(uint16_t expected_size=0)](../classes/class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmSecureContextSim7600](../classes/class_tiny_gsm_sim7600_1_1_gsm_secure_context_sim7600.md)
  - Secure context constructors and initialization ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [GsmSecureContextSim7600()](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, uint8_t contextIndex=TINY_GSM_DEFAULT_SSL_CTX)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, int contextIndex)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, SSLAuthMode sslAuthMode, SSLVersion sslVersion=SSLVersion::TLS1_2, const char* CAcertName=nullptr, const char* clientCertName=nullptr, const char* clientKeyName=nullptr)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, uint8_t contextIndex, SSLAuthMode sslAuthMode, SSLVersion sslVersion=SSLVersion::TLS1_2, const char* CAcertName=nullptr, const char* clientCertName=nullptr, const char* clientKeyName=nullptr)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, const char* pskIdent, const char* psKey, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, uint8_t contextIndex, const char* pskIdent, const char* psKey, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, uint8_t contextIndex, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [GsmSecureContextSim7600(TinyGsmSim7600& modem, int contextIndex, const char* pskTableName, SSLVersion sslVersion=SSLVersion::TLS1_2)](../classes/class_gsm_secure_context.md)
    - [init(TinyGsmSim7600* modem, uint8_t contextIndex=TINY_GSM_DEFAULT_SSL_CTX)](../classes/class_gsm_secure_context.md#a8fed605792bff749384631b9eee780f7)
    - [isAttached()](../classes/class_gsm_secure_context.md#a9dc81138f8352b3d99ac71ca2e37be75)
    - [getSSLContextIndex()](../classes/class_gsm_secure_context.md#ab51b6e334d3bd90ebd5484a051e50371)
  - Secure context configuration functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setSSLAuthMode(SSLAuthMode mode)](../classes/class_gsm_secure_context.md#a83dfa7bb8b4a87131efa413e736fb0b7)
    - [setSSLVersion(SSLVersion version)](../classes/class_gsm_secure_context.md#a908d057993bfe10242450841b4fbaf41)
  - Secure context certificate assignment functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setCACertName(const char* CAcertName)](../classes/class_gsm_secure_context.md#a2d4559db82c00341d6a6da5f16efa7f0)
    - [setCACertName(const String& CAcertName)](../classes/class_gsm_secure_context.md#a86165d21fdaa734b85c8abe475d97b32)
    - [setClientCredentials(const char* clientCertName, const char* clientKeyName)](../classes/class_gsm_secure_context.md#a5a9b2d1c62d8ead4d77e59d92d32e206)
    - [setClientCredentials(const String& clientCertName, const String& clientKeyName)](../classes/class_gsm_secure_context.md#a4fa4b1f5f808ff415e2ce8d690b677a7)
  - Secure context PSK assignment functions ([TinyGsmSSL.tpp](../files/_tiny_gsm_s_s_l_8tpp.md))
    - [setPSKTableName(const char* pskTableName)](../classes/class_gsm_secure_context.md#a8ebb32a5e43f68c78d870d0292296503)
    - [setPSKTableName(const String& pskTableName)](../classes/class_gsm_secure_context.md#a1c6ab7ee6482ea3eb205c4390e76ebe6)
    - [setPreSharedKey(const char* pskIdent, const char* psKey)](../classes/class_gsm_secure_context.md#ac352727e01f6988e25f5ffc740a0c4ce)
    - [setPreSharedKey(const String& pskIdent, const String& psKey)](../classes/class_gsm_secure_context.md#ab18a08cdd05b57ba0b62c9032a046a17)

## Classes

| | Name |
| --- | --- |
| struct | **TinyGsmSim7600ModemConfig** |
| struct | **TinyGsmSim7600TcpConfig** |
| struct | **TinyGsmSim7600SslConfig** |
| class | **TinyGsmSim7600** |
| class | **TinyGsmSim7600::GsmClientSim7600** |
| class | **TinyGsmSim7600::GsmClientSecureSim7600** |
| class | **TinyGsmSim7600::GsmSecureContextSim7600** |

## Types

| | Name |
| --- | --- |
| enum class | [Sim7600RegStatus](#ga8a75251b1d635980b09eaf7a4434ee0c) { REG_NO_RESULT = -1, REG_UNREGISTERED = 0, REG_SEARCHING = 2, REG_DENIED = 3, REG_OK_HOME = 1, REG_OK_ROAMING = 5, REG_UNKNOWN = 4 }<br>Registration status. |

### Sim7600RegStatus

<a id="ga8a75251b1d635980b09eaf7a4434ee0c"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0ca86fb562e1effb927eaa8c4b589b35ea4"></a>&#8203;REG_NO_RESULT | -1 | No registration result. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0ca32defd45dbfe90deba90d0f975bf987b"></a>&#8203;REG_UNREGISTERED | 0 | Not registered on the network. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0caa594750c725ee43e3bf280da67f2d669"></a>&#8203;REG_SEARCHING | 2 | Searching for network. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0cafeab7478b9fdfd18915c9c113d65e151"></a>&#8203;REG_DENIED | 3 | Registration denied. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0cafdaf36ec336471812c96b8bb425ecb3d"></a>&#8203;REG_OK_HOME | 1 | Registered on the home network. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0caad256d207984ef2b1be1cd0c4d612d85"></a>&#8203;REG_OK_ROAMING | 5 | Registered on a roaming network. |
| <a id="gga8a75251b1d635980b09eaf7a4434ee0cacba457ae7d1a3cca36b7aaf20b3eea56"></a>&#8203;REG_UNKNOWN | 4 | Unknown registration status. |

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
