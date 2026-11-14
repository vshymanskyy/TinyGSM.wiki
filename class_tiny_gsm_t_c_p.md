<!--
---
title: "TinyGsmTCP"
description: "The CRTP parent class for TCP functions of the modem."
id: "class_tiny_gsm_t_c_p"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmTCP.tpp"
source_line: 103
generated_at: "2026-11-13"
---
-->

# TinyGsmTCP (class)

**Module:** **[TinyGsmTCP](class_tiny_gsm_t_c_p.html)**
The CRTP parent class for TCP functions of the modem.

`#include <src/mixins/TinyGsmTCP.tpp>`

## Socket listening functions

| | Name |
| --- | --- |
| void | **[maintain](#a35e2f8d26fd77dd0c217631b153d41bc)**()<br>Maintain the modem connection and check for incoming data. |
| uint8_t | **[findFirstUnassignedMux](#adbba649e6d8ebc2bf4ff4070c74cb37a)**(uint8_t availableMuxCount = TcpConfig::kMuxCount)<br>Find the number of the first unassigned mux socket. |
| [GsmClient](class_gsm_client.md)< modemType, tcpConfig > \* | **[getClient](#a7b43cb1f2bb66a49328df806d5fee8a7)**(uint8_t mux)<br>Look up the client registered at a mux socket. |
| const [GsmClient](class_gsm_client.md)< modemType, tcpConfig > \* | **[getClient](#a06e73b9df96a1548812de5a01634590c)**(uint8_t mux)<br>Look up the client registered at a mux socket. |
| [GsmClient](class_gsm_client.md)< modemType, tcpConfig > \* | **[findFirstClient](#a81c81c9e07dd8eb6f866c42cecb5390c)**(bool secure)<br>Find the first registered client of the requested type. |
| const [GsmClient](class_gsm_client.md)< modemType, tcpConfig > \* | **[findFirstClient](#a00b0082c4dac80fade7021d4f5e0a9fe)**(bool secure)<br>Find the first registered client of the requested type. |
| [GsmClient](class_gsm_client.md)< modemType, tcpConfig > \* | **[findFirstIdleClient](#aeb74dfa556c997d9e5cae77fefb62978)**(bool secure)<br>Find the first idle registered client of the requested type. |

## Public Functions Documentation

### Socket listening functions

#### function maintain()

<a id="a35e2f8d26fd77dd0c217631b153d41bc"></a>&#8203;

```cpp
void maintain()
```

#### function findFirstUnassignedMux(uint8_t)

<a id="adbba649e6d8ebc2bf4ff4070c74cb37a"></a>&#8203;

```cpp
uint8_t findFirstUnassignedMux(uint8_t availableMuxCount = TcpConfig::kMuxCount)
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
GsmClient< modemType, tcpConfig > * getClient(uint8_t mux)
```

The returned pointer is borrowed from the application-owned client registry. It becomes invalid if that client is destroyed, detached, or reinitialized.

- **Parameters**:
  - **mux** The zero-indexed position in the modem's socket array.
- **Return**: The registered client, or <code>nullptr</code> if the mux is invalid or no client is registered there.

#### function getClient(uint8_t)

<a id="a06e73b9df96a1548812de5a01634590c"></a>&#8203;

```cpp
const GsmClient< modemType, tcpConfig > * getClient(uint8_t mux)
```

The returned pointer is borrowed from the application-owned client registry. It becomes invalid if that client is destroyed, detached, or reinitialized.

- **Parameters**:
  - **mux** The zero-indexed position in the modem's socket array.
- **Return**: The registered client, or <code>nullptr</code> if the mux is invalid or no client is registered there.

#### function findFirstClient(bool)

<a id="a81c81c9e07dd8eb6f866c42cecb5390c"></a>&#8203;

```cpp
GsmClient< modemType, tcpConfig > * findFirstClient(bool secure)
```

This performs only a local socket-array search and does not communicate with the modem. For dynamic-mux modems, the array contains only clients whose mux has already been assigned and registered during a connection. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching registered client, or <code>nullptr</code> if none is registered.

#### function findFirstClient(bool)

<a id="a00b0082c4dac80fade7021d4f5e0a9fe"></a>&#8203;

```cpp
const GsmClient< modemType, tcpConfig > * findFirstClient(bool secure)
```

This performs only a local socket-array search and does not communicate with the modem. For dynamic-mux modems, the array contains only clients whose mux has already been assigned and registered during a connection. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching registered client, or <code>nullptr</code> if none is registered.

#### function findFirstIdleClient(bool)

<a id="aeb74dfa556c997d9e5cae77fefb62978"></a>&#8203;

```cpp
GsmClient< modemType, tcpConfig > * findFirstIdleClient(bool secure)
```

This helper applies only to static-mux modems. Calling connected() may communicate with the modem while checking whether a matching client is idle. The returned pointer is borrowed from the application-owned client registry and follows the same lifetime rules as [getClient()](class_tiny_gsm_t_c_p.md#a7b43cb1f2bb66a49328df806d5fee8a7).

- **Parameters**:
  - **secure** If true, search for a secure client; otherwise search for an unsecured client.
- **Return**: The first matching disconnected client, or <code>nullptr</code> if none is available or the modem uses dynamic mux assignment.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
