---
title: "Espressif ESP8266 (Non-OS)"
description: "Manufacturer: Espressif. Models: ESP8266 (Non-OS AT firmware, version ~1.7.4)."
id: "group__espressif__esp8266__nonos"
kind: "group"
project: "TinyGSM"
version: "0.12.0"
generated_at: "2026-10-26"
---

# Espressif ESP8266 (Non-OS) (group)

**Module:** **[Supported Modules](group__group__supported__modules.html)** **/** **[Espressif AT](group__espressif__at.html)** **/** **[Espressif ESP8266 (Non-OS)](group__espressif__esp8266__nonos.html)**
Manufacturer: Espressif. Models: ESP8266 (Non-OS AT firmware, version ~1.7.4).

> [!WARNING]
> This is an outdated modem firmware. Please update your module to the latest version.

<!-- end alert -->

## Connection Information

- Combined TCP/SSL sockets:
  - 5
  - Using more than 1 SSL socket at a time may cause the module to crash.
- SSL contexts: 2
- Socket Buffering:
  - The modem does **not** have an internal buffer for incoming data.
  - You must set the buffer size in this library to be larger than your largest expected incoming packet, or you will lose incoming data.
- Socket Numbering:
  - The modem respects user-specified multiplexing channel numbers/identifiers for socket connections.

## Supported Public Functions

- [TinyGsmESP8266NonOS](../classes/class_tiny_gsm_e_s_p8266_non_o_s.md)
  - GSM Modem Constructor
    - [TinyGsmESP8266NonOS(Stream& stream)](../classes/class_tiny_gsm_e_s_p8266_non_o_s.md#aec72c47b2811057db76b615de12a7fca)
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
    - [powerOff()](../classes/class_tiny_gsm_modem.md#ac6d0ce36377992e00b0d38c5cb1a9126)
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
  - Utilities ([TinyGsmModem.tpp](../files/_tiny_gsm_modem_8tpp.md))
    - [streamPrint(T last)](../classes/class_tiny_gsm_modem.md#a03866a35c711956553c8acf7fd84aed4)
    - [streamPrint(T head, Args... tail)](../classes/class_tiny_gsm_modem.md#a571ab0adb68e9ccf086d93d13f8fa9f3)
    - [streamWrite(const char* data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamWrite(GsmConstStr data, uint16_t len)](../classes/class_tiny_gsm_modem.md#a2c3e4abbc6c1b8550bb216bc05dbc1e5)
    - [streamClear()](../classes/class_tiny_gsm_modem.md#a7879aad8a0f9def7cd8d7450800b2d64)
    - [streamDump(int16_t expected_len)](../classes/class_tiny_gsm_modem.md#a20ccc061bab4e038a8800c244e761ecd)
- [GsmClientESP8266NonOS](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_e_s_p8266_non_o_s.md)
  - Client constructors and initialization
    - [GsmClientESP8266NonOS()](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_e_s_p8266_non_o_s.md#a8a8bf71fde853c3c517d23466e42b132)
    - [GsmClientESP8266NonOS(TinyGsmESP8266NonOS& modem, uint8_t mux=0)](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_e_s_p8266_non_o_s.md#ac00cab445b602b9c398d6f0679f62600)
    - [init(TinyGsmESP8266NonOS* modem, uint8_t mux=0)](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_e_s_p8266_non_o_s.md#ad382c03e0c365b997704c9515a072d98)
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
- [GsmClientSecureESP8266NonOS](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_secure_e_s_p8266_non_o_s.md)
  - Secure client constructors and initialization
    - [GsmClientSecureESP8266NonOS()](../classes/class_gsm_client.md)
    - [GsmClientSecureESP8266NonOS()](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_secure_e_s_p8266_non_o_s.md#aa8f1e4522cab7fb4927d77395b4e79d8)
    - [GsmClientSecureESP8266NonOS(TinyGsmESP8266NonOS& modem, uint8_t mux=0)](../classes/class_gsm_client.md)
    - [GsmClientSecureESP8266NonOS(TinyGsmESP8266NonOS& modem, uint8_t mux=0)](../classes/class_tiny_gsm_e_s_p8266_non_o_s_1_1_gsm_client_secure_e_s_p8266_non_o_s.md#a2dd84c1b4a34f2de2411974aa1f319c4)
    - [init(TinyGsmESP8266NonOS* modem, uint8_t mux=0)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
  - Secure client constructors and initialization ([TinyGsmTCP.tpp](../files/_tiny_gsm_t_c_p_8tpp.md))
    - [init(TinyGsmESP8266NonOS* modem, uint8_t mux)](../classes/class_gsm_client.md#a3dc5e17ba6749c68983d3bf39fabb29e)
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

## Classes

| | Name |
| --- | --- |
| struct | **TinyGsmESP8266NonOSModemConfig** |
| struct | **TinyGsmESP8266NonOSTcpConfig** |
| class | **TinyGsmESP8266NonOS** |
| class | **TinyGsmESP8266NonOS::GsmClientESP8266NonOS** |
| class | **TinyGsmESP8266NonOS::GsmClientSecureESP8266NonOS** |

## Types

| | Name |
| --- | --- |
| enum class | [ESP8266NonOSRegStatus](#ga80b205ca7c2feeadab267cf0bc853171) { REG_UNINITIALIZED = 0, REG_UNREGISTERED = 1, REG_OK_IP = 2, REG_OK_TCP = 3, REG_OK_NO_TCP = 4, REG_DENIED = 5, REG_UNKNOWN = 6 }<br>Status of ESP8266 station interface. |

### ESP8266NonOSRegStatus

<a id="ga80b205ca7c2feeadab267cf0bc853171"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="gga80b205ca7c2feeadab267cf0bc853171aa7d35bd6c3ed36753cd80c453a6d5d80"></a>&#8203;REG_UNINITIALIZED | 0 | ESP8266 station is not initialized. |
| <a id="gga80b205ca7c2feeadab267cf0bc853171a32defd45dbfe90deba90d0f975bf987b"></a>&#8203;REG_UNREGISTERED | 1 | ESP8266 station is initialized, but not started a Wi-Fi connection yet. |
| <a id="gga80b205ca7c2feeadab267cf0bc853171a85d547aed737c8e96ae98e89fd9829b4"></a>&#8203;REG_OK_IP | 2 | ESP8266 station connected to an AP and has obtained IP. |
| <a id="gga80b205ca7c2feeadab267cf0bc853171a49c1e9f40de09583c50084a859e5e177"></a>&#8203;REG_OK_TCP | 3 | ESP8266 station created a TCP or UDP transmission. |
| <a id="gga80b205ca7c2feeadab267cf0bc853171a3b9d965c8670be42692b1830536b3824"></a>&#8203;REG_OK_NO_TCP | 4 | the TCP or UDP transmission of ESP8266 station disconnected |
| <a id="gga80b205ca7c2feeadab267cf0bc853171afeab7478b9fdfd18915c9c113d65e151"></a>&#8203;REG_DENIED | 5 | ESP8266 station did NOT connect to an AP. |
| <a id="gga80b205ca7c2feeadab267cf0bc853171acba457ae7d1a3cca36b7aaf20b3eea56"></a>&#8203;REG_UNKNOWN | 6 | ESP8266 station is in an unknown state. |

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
