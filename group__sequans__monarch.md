<!--
---
title: "Sequans Monarch"
description: "Manufacturer: Sequans. Models: Monarch."
id: "group__sequans__monarch"
kind: "group"
project: "TinyGSM"
version: "0.13.0"
generated_at: "2026-11-09"
---
-->

# Sequans Monarch (group)

**Module:** **[Supported Modules](group__group__supported__modules.html)** **/** **[Sequans](group__group__sequans.html)** **/** **[Sequans Monarch](group__sequans__monarch.html)**
Manufacturer: Sequans. Models: Monarch.

## Connection Information

- Combined TCP/SSL sockets:
  - 6
  - Unlike most modules, the sockets are numbered starting at 1, not 0.
- SSL contexts (security profiles):
  - 6
- Socket Buffering:
  - The modem has an internal buffer for incoming data.
- Socket Numbering:
  - The modem respects user-specified multiplexing channel numbers/identifiers for socket connections.

## Supported Public Functions

- [TinyGsmSequansMonarch](class_tiny_gsm_sequans_monarch.md)
  - GSM Modem Constructor
    - [TinyGsmSequansMonarch(Stream& stream)](class_tiny_gsm_sequans_monarch.md#a8adb84c1b073550c082b70fec2c894dd)
  - Basic functions ([TinyGsmModem.tpp](_tiny_gsm_modem_8tpp.md))
    - [begin(const char* pin=nullptr)](class_tiny_gsm_modem.md#ae4397a65939a770e478e29c718d13e59)
    - [init(const char* pin=nullptr)](class_tiny_gsm_modem.md#a27f7f71fb1a2008dc57f6d454564022c)
    - [sendAT(Args... cmd)](class_tiny_gsm_modem.md#afa190e606feb7831c86094577064d2e6)
    - [setBaud(uint32_t baud)](class_tiny_gsm_modem.md#a279bffb4e905f1150dadab726e8482f2)
    - [forceModemBaud(StreamObject& at_serial, uint32_t targetBaud)](class_tiny_gsm_modem.md#a0ff68001b77fed375db7e048bc5ab5f4)
    - [testAT(uint32_t timeout_ms=10000L)](class_tiny_gsm_modem.md#a5bfedec6b19edfbcbc0a5832fff7d603)
    - [waitResponse(uint32_t timeout_ms, String& data, GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](class_tiny_gsm_modem.md#a4416426fc61492fcb761139b85f1535b)
    - [waitResponse(uint32_t timeout_ms, GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](class_tiny_gsm_modem.md#a5d04ca30762417cd04f0df3b620b6df7)
    - [waitResponse(GsmConstStr r1=GFP(ModemConfig::GSM_OK), GsmConstStr r2=GFP(ModemConfig::GSM_ERROR), GsmConstStr r3=nullptr, GsmConstStr r4=nullptr, GsmConstStr r5=nullptr, GsmConstStr r6=nullptr, GsmConstStr r7=nullptr, GsmConstStr r8=nullptr)](class_tiny_gsm_modem.md#ac8849ac15a91800244750682561c3938)
    - [getConfiguredModem()](class_tiny_gsm_modem.md#a2f9a76aa8ef51867e560196a8261c170)
    - [getModemInfo()](class_tiny_gsm_modem.md#a587c942eefa8b4905da4cfaf79d04c53)
    - [getModemName()](class_tiny_gsm_modem.md#a500246b8d736f654ffd91db17664e42a)
    - [getModemManufacturer()](class_tiny_gsm_modem.md#a3bf0eb3d18cefc70a0277103719873aa)
    - [getModemModel()](class_tiny_gsm_modem.md#ae0ca787c0bb16776f3b326a899c39d4e)
    - [getModemRevision()](class_tiny_gsm_modem.md#a748dce8b32f1a5d4ca0f9bf9a5ea55a2)
    - [getModemSerialNumber()](class_tiny_gsm_modem.md#a3a13f308ec6beb7e2a270d1ece67978e)
    - [factoryDefault()](class_tiny_gsm_modem.md#a229a18e6a1226a51301ba3a41f75947d)
  - Power functions ([TinyGsmModem.tpp](_tiny_gsm_modem_8tpp.md))
    - [restart(const char* pin=nullptr)](class_tiny_gsm_modem.md#a986567555e19bc82fc3f4f154f89de40)
    - [powerOff()](class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)
    - [radioOff()](class_tiny_gsm_modem.md#a084efec47f33f71933c2084bf4c3fead)
    - [sleepEnable(bool enable=true)](class_tiny_gsm_modem.md#ae293a3c9ef0c55ce7dbc05a29dd5c3a7)
    - [setPhoneFunctionality(uint8_t fun, bool reset=false)](class_tiny_gsm_modem.md#a496f2e6fb026bea432f2f3d31b50d2be)
  - Generic network functions ([TinyGsmModem.tpp](_tiny_gsm_modem_8tpp.md))
    - [getRegistrationStatus()](class_tiny_gsm_modem.md#a75286fdda3bb1672f1c88a06d010c04d)
    - [isNetworkConnected()](class_tiny_gsm_modem.md#ac6923f6667d67ec47e88a15d34d365fe)
    - [waitForNetwork(uint32_t timeout_ms=60000L, bool check_signal=false)](class_tiny_gsm_modem.md#a8cdad3a71c520124dd1d5aed16ee726b)
    - [getSignalQuality()](class_tiny_gsm_modem.md#a714c21a155a823bb32a7be87fde815bd)
    - [getLocalIP()](class_tiny_gsm_modem.md#a69cbe284005cf8831b0155f5ba721d87)
    - [localIP()](class_tiny_gsm_modem.md#ab6aae9d6513ea9496f79704367eeff44)
  - SIM card functions ([TinyGsmCellularData.tpp](_tiny_gsm_cellular_data_8tpp.md))
    - [simUnlock(const char* pin)](class_tiny_gsm_cellular_data.md#a46b40b70163ca37dd1883f6e1bec7272)
    - [getSimCCID()](class_tiny_gsm_cellular_data.md#a2394167c2b2c642ace167c119c3deeb4)
    - [getIMEI()](class_tiny_gsm_cellular_data.md#a3f0b243a229a2aff6734338079d2e4e0)
    - [getIMSI()](class_tiny_gsm_cellular_data.md#a347b32fc42b5e83a9de8c1aed89f2b8f)
    - [getSimStatus(uint32_t timeout_ms=10000L)](class_tiny_gsm_cellular_data.md#aa8dce718093a53a8be05dd75958f721b)
  - Cellular data functions ([TinyGsmCellularData.tpp](_tiny_gsm_cellular_data_8tpp.md))
    - [dataConnect(const char* apn, const char* user=nullptr, const char* pwd=nullptr)](class_tiny_gsm_cellular_data.md#a3f5c815c342ec843815275714f49ea38)
    - [dataDisconnect()](class_tiny_gsm_cellular_data.md#a9cd2d7200cca08f6c77c5d0d7ad23297)
    - [isDataConnected()](class_tiny_gsm_cellular_data.md#a1986a60dd0359e7f7fcc00714bb7b596)
    - [gprsConnect(const char* apn, const char* user=nullptr, const char* pwd=nullptr)](class_tiny_gsm_cellular_data.md#a5e70cb2c0089d90785b4fbacad7d9cc6)
    - [gprsDisconnect()](class_tiny_gsm_cellular_data.md#a9d9449ead109f7cd29c1f1a51b05262c)
    - [isGprsConnected()](class_tiny_gsm_cellular_data.md#a5320772696eee50a92607c08aeffe4f5)
    - [getOperator()](class_tiny_gsm_cellular_data.md#a9f2024e87d6ee10f9ba63ba2d3803d83)
  - Socket listening functions ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [maintain()](class_tiny_gsm_t_c_p.md#a35e2f8d26fd77dd0c217631b153d41bc)
    - [findFirstUnassignedMux(uint8_t availableMuxCount=TcpConfig::kMuxCount)](class_tiny_gsm_t_c_p.md#adbba649e6d8ebc2bf4ff4070c74cb37a)
  - Phone call functions ([TinyGsmCalling.tpp](_tiny_gsm_calling_8tpp.md))
    - [callNumber(const String& number)](class_tiny_gsm_calling.md#ac37617522cec7757a026ff4afde827e2)
    - [callHangup()](class_tiny_gsm_calling.md#ad526aeba6fa6c5cadfc62bf0be261cb7)
    - [dtmfSend(char cmd, int duration_ms=100)](class_tiny_gsm_calling.md#a8bcc2a98729f0c4fe2b4a67d1a1e3cfc)
  - Text messaging (SMS) functions ([TinyGsmSMS.tpp](_tiny_gsm_s_m_s_8tpp.md))
    - [sendUSSD(const String& code)](class_tiny_gsm_s_m_s.md#a0d0e6c715e06650381620ec1417edcfd)
    - [sendSMS(const String& number, const String& text)](class_tiny_gsm_s_m_s.md#afbbd31f4c58b16319bef3e3b9e42b5dd)
    - [sendSMS_UTF16(const char* const number, const void* text, size_t len)](class_tiny_gsm_s_m_s.md#a430127e129d6fb41b643a0364deca94b)
  - Time functions ([TinyGsmTime.tpp](_tiny_gsm_time_8tpp.md))
    - [getGSMDateTime(TinyGSMDateTimeFormat format)](class_tiny_gsm_time.md#adaaa4aba622ee5d874fcc2abc6109e84)
    - [getNetworkTime(int* year, int* month, int* day, int* hour, int* minute, int* second, float* timezone)](class_tiny_gsm_time.md#a68d9baf6ba1f006441b3d71e5e058cdb)
    - [getNetworkEpoch(TinyGSM_EpochStart epoch=TinyGSM_EpochStart::UNIX)](class_tiny_gsm_time.md#a96cf8b52cd88938c4211d17de826376e)
  - Temperature functions ([TinyGsmTemperature.tpp](_tiny_gsm_temperature_8tpp.md))
    - [getTemperature()](class_tiny_gsm_temperature.md#aab76cfbab3183877b3fa4f005cdbc394)
  - Utilities ([TinyGsmModem.tpp](_tiny_gsm_modem_8tpp.md))
    - [streamPrint(T last)](class_tiny_gsm_modem.md#a03866a35c711956553c8acf7fd84aed4)
    - [streamPrint(T head, Args... tail)](class_tiny_gsm_modem.md#a571ab0adb68e9ccf086d93d13f8fa9f3)
    - [streamWrite(const char* data, uint16_t len)](class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamWrite(GsmConstStr data, uint16_t len)](class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamClear()](class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)
    - [streamDump(int16_t expected_len)](class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)
- [GsmClientSequansMonarch](class_tiny_gsm_sequans_monarch_1_1_gsm_client_sequans_monarch.md)
  - Client constructors and initialization
    - [GsmClientSequansMonarch()](class_tiny_gsm_sequans_monarch_1_1_gsm_client_sequans_monarch.md#adccb4f71d9126d2c03d7c7a4e65c2bb2)
    - [GsmClientSequansMonarch(TinyGsmSequansMonarch& modem, uint8_t mux=0)](class_tiny_gsm_sequans_monarch_1_1_gsm_client_sequans_monarch.md#aa1a2b3409d9f52fc5f69326f3ce4e1ba)
  - Arduino Client interface ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [connect(const char* host, uint16_t port, int timeout_s)](class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a)
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop(uint32_t maxWaitMs)](class_gsm_client.md#a138ad35447383cc62d99c037743e4210)
    - [stop()](class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
    - [isAttached()](class_gsm_client.md#a93f9f7b5506360d1acbf7fb7d319f75c)
    - [detach()](class_gsm_client.md#acb2ed428effc66f54c68ec477aebe411)
  - Extended Client API ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [endWrite(uint16_t expected_size=0)](class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)
- [GsmClientSecureSequansMonarch](class_tiny_gsm_sequans_monarch_1_1_gsm_client_secure_sequans_monarch.md)
  - Secure client constructors and initialization
    - [GsmClientSecureSequansMonarch()](class_gsm_client.md)
    - [GsmClientSecureSequansMonarch()](class_tiny_gsm_sequans_monarch_1_1_gsm_client_secure_sequans_monarch.md#a65a7568a953cd9308f1534c3572cd7a6)
    - [GsmClientSecureSequansMonarch(TinyGsmSequansMonarch& modem, uint8_t mux=0)](class_gsm_client.md)
    - [GsmClientSecureSequansMonarch(TinyGsmSequansMonarch& modem, uint8_t mux=0)](class_tiny_gsm_sequans_monarch_1_1_gsm_client_secure_sequans_monarch.md#aa15aaa89822486c1b5b67824e8149ac5)
  - Secure client constructors and initialization ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [init(TinyGsmSequansMonarch* modem, uint8_t mux=0, bool strictAttach=false)](class_gsm_client.md#ae3ee4c7ba5b0cb8cab75d17a35b1ddf9)
    - [init(TinyGsmSequansMonarch& modem, uint8_t mux=0, bool strictAttach=false)](class_gsm_client.md#a634cebf24566373e04d29f43009bd1f9)
  - Arduino Client interface
    - [connect(const char* host, uint16_t port, int timeout_s)](class_tiny_gsm_sequans_monarch_1_1_gsm_client_secure_sequans_monarch.md#a3e588ffc0b254e00ac6e62a84904efb1)
  - Arduino Client interface ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [connect(IPAddress ip, uint16_t port, int timeout_s)](class_gsm_client.md#aec4d4702d5652a7ccce867f0dcb1fd29)
    - [connect(const char* host, uint16_t port)](class_gsm_client.md#a6e86eac67796044a92dba6695e2f6f9f)
    - [connect(IPAddress ip, uint16_t port)](class_gsm_client.md#a19fa0b322c6fb17a1d0de28d747222ec)
    - [stop(uint32_t maxWaitMs)](class_gsm_client.md#a138ad35447383cc62d99c037743e4210)
    - [stop()](class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720)
    - [write(const uint8_t* buf, size_t size)](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)
    - [write(uint8_t c)](class_gsm_client.md#a3afda0b395cdc163a542915c90c3647b)
    - [available()](class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)
    - [read(uint8_t* buf, size_t size)](class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)
    - [read()](class_gsm_client.md#af3b9f9b2908979e751098c222fc655d4)
    - [peek()](class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)
    - [flush()](class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)
    - [connected()](class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)
    - [isAttached()](class_gsm_client.md#a93f9f7b5506360d1acbf7fb7d319f75c)
    - [detach()](class_gsm_client.md#acb2ed428effc66f54c68ec477aebe411)
  - Secure client configuration
    - [setStrictSSL(bool strict)](class_tiny_gsm_sequans_monarch_1_1_gsm_client_secure_sequans_monarch.md#a26aba20fa131fc673c2fdbabb808c0a5)
  - Extended Client API ([TinyGsmTCP.tpp](_tiny_gsm_t_c_p_8tpp.md))
    - [getMux()](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)
    - [getConnectionID()](class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)
    - [endWrite(uint16_t expected_size=0)](class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)

## Classes

| | Name |
| --- | --- |
| struct | **TinyGsmSequansMonarchModemConfig** |
| struct | **TinyGsmSequansMonarchTcpConfig** |
| class | **TinyGsmSequansMonarch** |
| class | **TinyGsmSequansMonarch::GsmClientSequansMonarch** |
| class | **TinyGsmSequansMonarch::GsmClientSecureSequansMonarch** |

## Types

| | Name |
| --- | --- |
| enum class | [MonarchRegStatus](#gac1a8f0b0b73c7a34006033c557ebb511) { REG_NO_RESULT = -1, REG_UNREGISTERED = 0, REG_SEARCHING = 2, REG_DENIED = 3, REG_OK_HOME = 1, REG_OK_ROAMING = 5, REG_UNKNOWN = 4 }<br>Registration status. |

### MonarchRegStatus

<a id="gac1a8f0b0b73c7a34006033c557ebb511"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511a86fb562e1effb927eaa8c4b589b35ea4"></a>&#8203;REG_NO_RESULT | -1 | No registration result. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511a32defd45dbfe90deba90d0f975bf987b"></a>&#8203;REG_UNREGISTERED | 0 | Not registered on the network. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511aa594750c725ee43e3bf280da67f2d669"></a>&#8203;REG_SEARCHING | 2 | Searching for network. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511afeab7478b9fdfd18915c9c113d65e151"></a>&#8203;REG_DENIED | 3 | Registration denied. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511afdaf36ec336471812c96b8bb425ecb3d"></a>&#8203;REG_OK_HOME | 1 | Registered on the home network. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511aad256d207984ef2b1be1cd0c4d612d85"></a>&#8203;REG_OK_ROAMING | 5 | Registered on a roaming network. |
| <a id="ggac1a8f0b0b73c7a34006033c557ebb511acba457ae7d1a3cca36b7aaf20b3eea56"></a>&#8203;REG_UNKNOWN | 4 | Unknown registration status. |

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
