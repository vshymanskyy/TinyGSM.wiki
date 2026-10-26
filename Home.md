---
title: "TinyGSM Wiki Home"
date: 2026-10-26
tags: [TinyGSM, wiki]
---

![TinyGSM logo](https://cdn.rawgit.com/vshymanskyy/TinyGSM/ffac7710ec93ec36648ec336b08a5856dcba6154/extras/logo.svg)

# TinyGSM

A small Arduino library for AT-command-based internet modules, that just works.

## Documentation Pages

- [TinyGSM](pages/index.md)
  - [Supported Module Functions](pages/page_supported_module_functions.md)
  - [TinyGSM Modem Client Configuration Summary](pages/page_supported_module_configuration.md)
  - [ChangeLog](pages/change_log.md)
  - [Todo List](pages/todo.md)
  - [Deprecated List](pages/deprecated.md)
- [TinyGSM Examples](pages/page_the_examples.md)
  - [Basic Examples](pages/page_examples_basic_connections.md)
    - [HTTP Client](pages/example_http_client.md)
    - [HTTPS Client](pages/example_https_client.md)
    - [MQTT Client](pages/example_mqtt_client.md)
    - [Web Client](pages/example_web_client.md)
  - [Complex Connections](pages/page_examples_complex_connections.md)
    - [AWS IoT Core](pages/example_aws_iot_core.md)
    - [File Download](pages/example_file_download.md)
    - [Multiple Connections](pages/example_multiple_connections.md)
    - [Multiple Modules](pages/example_multiple_modules.md)
  - [Special Libraries](pages/page_examples_special_libraries.md)
    - [Blynk Client](pages/example_blynk_client.md)
  - [Library Features](pages/page_examples_library_features.md)
    - [All Functions](pages/example_all_functions.md)
    - [Capability Query](pages/example_capability_query.md)
  - [Use Cases](pages/page_examples_use_cases.md)
    - [Hologram Dash](pages/example_hologram_dash.md)
    - [SIM800 SSL Set Cert](pages/example_sim800_ssl_set_cert.md)
  - [TinyGSM Tools](pages/page_the_tools.md)
    - [AT Debug](pages/tool_at_debug.md)
    - [Diagnostics](pages/tool_diagnostics.md)
    - [Factory Reset](pages/tool_factory_reset.md)
    - [Espressif Firmware Update](pages/tool_esp_update.md)
    - [Test Build](pages/tool_test_build.md)

## Supported Modules

- [Supported Modules](modules/group__group__supported__modules.md)
  - [Ai-Thinker](modules/group__group__ai__thinker.md) — Modules manufactured by [Ai-Thinker](https://www.ai-thinker.com/).
    - [Ai-Thinker A6 and A7](modules/group__aithinker__a6.md) — Manufacturer: Ai-Thinker. Models: A6, A7.
  - [Digi](modules/group__group__digi.md) — Modules manufactured by [Digi](https://www.digi.com/).
    - [Digi XBee and XBee3 cellular and WiFi modules](modules/group__digi__xbee.md) — Manufacturer: Digi. Models: XBee and XBee3 cellular and WiFi modules.
  - [Espressif AT](modules/group__espressif__at.md) — Manufacturer: Espressif. Models: ESP8266, ESP32.
    - [Espressif ESP32 (AT)](modules/group__espressif__esp32.md) — Manufacturer: Espressif. Models: ESP32 (AT firmware, version >= 3.2.0.0).
    - [Espressif ESP8266 (AT)](modules/group__espressif__esp8266.md) — Manufacturer: Espressif. Models: ESP8266 (AT firmware version ~2.3.0.0).
    - [Espressif ESP8266 (Non-OS)](modules/group__espressif__esp8266__nonos.md) — Manufacturer: Espressif. Models: ESP8266 (Non-OS AT firmware, version ~1.7.4).
  - [Neoway](modules/group__group__neoway.md) — Modules manufactured by [Neoway](https://www.neoway.com/).
    - [Neoway M590](modules/group__neoway__m590.md) — Manufacturer: Neoway. Models: M590.
  - [Quectel](modules/group__group__quectel.md) — Modules manufactured by [Quectel](https://www.quectel.com/).
    - [Quectel BG96 and BG95](modules/group__quectel__bg96.md) — Manufacturer: Quectel. Models: BG95, BG96.
    - [Quectel M95](modules/group__quectel__m95.md) — Manufacturer: Quectel. Models: M95.
    - [Quectel MC60 and MC60E](modules/group__quectel__mc60.md) — Manufacturer: Quectel. Models: MC60, MC60E.
  - [SIMCom](modules/group__group__simcom.md) — Modules manufactured by [SIMCom](https://www.simcom.com/).
    - [SIMCom A7672 Series](modules/group__simcom__a7672x.md) — Manufacturer: SIMCom. Models: A7672x (A7672E, A7672SA, A7672S, A7672G).
    - [SIMCom SIM53xx and SIM71xx](modules/group__simcom__sim5360.md) — Manufacturer: SIMCom. Models: SIM5320, SIM5360, SIM5300, SIM7100.
    - [SIMCom SIM70xx (SIM7000, SIM7070, SIM7080, SIM7090)](modules/group__simcom__sim70xx.md) — Manufacturer: SIMCom. Models: SIM7000, SIM7070, SIM7080, SIM7090.
      - [SIMCom SIM7000](modules/group__simcom__sim7000.md) — Manufacturer: SIMCom. Models: SIM7000.
      - [SIMCom SIM7000 (SSL toolkit)](modules/group__simcom__sim7000ssl.md) — Manufacturer: SIMCom. Models: SIM7000 (SSL toolkit).
      - [SIMCom SIM7070, SIM7080, SIM7090](modules/group__simcom__sim7080.md) — Manufacturer: SIMCom. Models: SIM7070, SIM7080, SIM7090.
    - [SIMCom SIM7500, SIM7600, SIM7800](modules/group__simcom__sim7600.md) — Manufacturer: SIMCom. Models: SIM7500, SIM7600, SIM7800.
    - [SIMCom SIM800, SIM900 and variants](modules/group__simcom__sim800.md) — Manufacturer: SIMCom. Models: SIM800 series, SIM900.
      - [SIMCom SIM808 and SIM868](modules/group__simcom__sim808.md) — Manufacturer: SIMCom. Models: SIM808, SIM868.
  - [Sequans](modules/group__group__sequans.md) — Modules manufactured by [Sequans](https://www.sequans.com/).
    - [Sequans Monarch](modules/group__sequans__monarch.md) — Manufacturer: Sequans. Models: Monarch.
  - [u-blox](modules/group__group__ublox.md) — Modules manufactured by [u-blox](https://www.u-blox.com/).
    - [u-blox 2G and 3G Cellular Modules](modules/group__ublox__cellular.md) — Manufacturer: u-blox. Models: 2G and 3G cellular modules, including LARA, LEON, LISA, MPCI, SARA-G, SARA-U, and TOBY modules.
    - [u-blox SARA-R4](modules/group__ublox__sara__r4.md) — Manufacturer: u-blox. Models: SARA-R4.
    - [u-blox SARA-R5](modules/group__ublox__sara__r5.md) — Manufacturer: u-blox. Models: SARA-R5.


## Contributed Pages

- [Board configuration](Contributed-Pages/Board-configuration)
- [Powering GSM module](Contributed-Pages/Powering-GSM-module)
