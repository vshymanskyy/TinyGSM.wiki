<!--
---
title: "TinyGsmSim7000SSL::GsmSecureContextSim7000SSL"
description: "Inner secure context."
id: "class_tiny_gsm_sim7000_s_s_l_1_1_gsm_secure_context_sim7000_s_s_l"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/modems/TinyGsmClientSIM7000SSL.h"
source_line: 246
generated_at: "2026-11-13"
---
-->

# TinyGsmSim7000SSL::GsmSecureContextSim7000SSL (class)

**Module:** **[TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.html)** **/** **[GsmSecureContextSim7000SSL](class_tiny_gsm_sim7000_s_s_l_1_1_gsm_secure_context_sim7000_s_s_l.html)**
Inner secure context.

`#include <src/modems/TinyGsmClientSIM7000SSL.h>`

Inherits from GsmSecureContext&lt;TinyGsmSim7000SSL, TinyGsmSim7000SSLSslConfig&gt;

## Secure context constructors and initialization

| | Name |
| --- | --- |
| bool | **[init](class_gsm_secure_context.md#a7fd3e1e27d2b1e665c634524e4128023)**([TinyGsmSim7000SSL](class_tiny_gsm_sim7000_s_s_l.md) \* modem, uint8_t contextIndex = 0, bool strictAttach = true)<br>Attach or reattach this object to a modem SSL context slot. |

## Secure context configuration functions

| | Name |
| --- | --- |
| void | **[setSSLAuthMode](class_gsm_secure_context.md#a83dfa7bb8b4a87131efa413e736fb0b7)**([SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) mode)<br>Set the SSL authentication mode. |
| void | **[setSSLVersion](class_gsm_secure_context.md#a908d057993bfe10242450841b4fbaf41)**([SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) version)<br>Set the SSL/TLS protocol version. |

## Secure context certificate assignment functions

| | Name |
| --- | --- |
| void | **[setCACertName](class_gsm_secure_context.md#a2d4559db82c00341d6a6da5f16efa7f0)**(const char \* CAcertName)<br>Set or clear the CA certificate file name. |
| void | **[setClientCredentials](class_gsm_secure_context.md#a5a9b2d1c62d8ead4d77e59d92d32e206)**(const char \* clientCertName, const char \* clientKeyName)<br>Set or clear the client certificate and private key. |

## Secure context PSK assignment functions

| | Name |
| --- | --- |
| void | **[setPSKTableName](class_gsm_secure_context.md#a8ebb32a5e43f68c78d870d0292296503)**(const char \* pskTableName)<br>Set or clear the PSK table file name. |
| void | **[setPreSharedKey](class_gsm_secure_context.md#ac352727e01f6988e25f5ffc740a0c4ce)**(const char \* pskIdent, const char \* psKey)<br>Set or clear a pre-shared key identity and key. |

## Public Functions

| | Name |
| --- | --- |
| bool | **[isAttached](class_gsm_secure_context.md#a9dc81138f8352b3d99ac71ca2e37be75)**()<br>Check whether this context is registered with a modem. |
| void | **[detach](class_gsm_secure_context.md#a708b5907477f7be792ee54ba150574b9)**()<br>Detach this context from its modem SSL context slot. |
| uint8_t | **[getSSLContextIndex](class_gsm_secure_context.md#ab51b6e334d3bd90ebd5484a051e50371)**()<br>Get the hardware SSL context index. |

## Public Functions Documentation

### function isAttached()

<a id="a9dc81138f8352b3d99ac71ca2e37be75"></a>&#8203;

```cpp
bool isAttached()
```

- **Return**: <code>true</code> when attached; otherwise <code>false</code>.

### function detach()

<a id="a708b5907477f7be792ee54ba150574b9"></a>&#8203;

```cpp
void detach()
```

This releases only the TinyGSM context registration. It does not erase configuration already applied to the modem.

### function getSSLContextIndex()

<a id="ab51b6e334d3bd90ebd5484a051e50371"></a>&#8203;

```cpp
uint8_t getSSLContextIndex()
```

- **Return**: The registered index, or <a href="_tiny_gsm_s_s_l_8tpp.html#a10d35708942586581bbce94e1838039f" class="m-doc">TINY_<wbr />GSM_<wbr />DEFAULT_<wbr />SSL_<wbr />CTX</a> when unattached.

## Public Functions Documentation

### Secure context constructors and initialization

#### function init(TinyGsmSim7000SSL \*, uint8_t, bool)

<a id="a7fd3e1e27d2b1e665c634524e4128023"></a>&#8203;

```cpp
bool init(TinyGsmSim7000SSL * modem, uint8_t contextIndex = 0, bool strictAttach = true)
```

Reattaching to the same modem and slot succeeds. An invalid index or null modem is rejected without changing the current attachment. When strictAttach is true, a slot registered to another context is rejected. When strictAttach is false, attachment falls back to the first free context slot. When changing slots, the old slot is detached only after the target slot has been validated.

- **Parameters**:
  - **modem** The modem that owns the hardware SSL context.
  - **contextIndex** The preferred zero-based hardware SSL context index.
  - **strictAttach** If true, require the requested slot. If false, allow fallback to the first free slot.
- **Return**: <code>true</code> if this object is registered in the requested slot; otherwise <code>false</code>.

### Secure context configuration functions

#### function setSSLAuthMode(SSLAuthMode)

<a id="a83dfa7bb8b4a87131efa413e736fb0b7"></a>&#8203;

```cpp
void setSSLAuthMode(SSLAuthMode mode)
```

- **Parameters**:
  - **mode** The SSL authentication mode.

#### function setSSLVersion(SSLVersion)

<a id="a908d057993bfe10242450841b4fbaf41"></a>&#8203;

```cpp
void setSSLVersion(SSLVersion version)
```

- **Parameters**:
  - **version** The SSL/TLS protocol version.

### Secure context certificate assignment functions

#### function setCACertName(const char \*)

<a id="a2d4559db82c00341d6a6da5f16efa7f0"></a>&#8203;

```cpp
void setCACertName(const char * CAcertName)
```

- **Parameters**:
  - **CAcertName** The CA certificate file name, or `nullptr` to clear it.

#### function setClientCredentials(const char \*, const char \*)

<a id="a5a9b2d1c62d8ead4d77e59d92d32e206"></a>&#8203;

```cpp
void setClientCredentials(const char * clientCertName, const char * clientKeyName)
```

Both names are stored only when both are non-null, non-empty, and fit in the configured buffers. Otherwise both stored names are cleared.

- **Parameters**:
  - **clientCertName** The client certificate file name.
  - **clientKeyName** The matching private-key file name.

### Secure context PSK assignment functions

#### function setPSKTableName(const char \*)

<a id="a8ebb32a5e43f68c78d870d0292296503"></a>&#8203;

```cpp
void setPSKTableName(const char * pskTableName)
```

- **Parameters**:
  - **pskTableName** The PSK table file name, or `nullptr` to clear it.

#### function setPreSharedKey(const char \*, const char \*)

<a id="ac352727e01f6988e25f5ffc740a0c4ce"></a>&#8203;

```cpp
void setPreSharedKey(const char * pskIdent, const char * psKey)
```

Both values are stored only when both are non-null, non-empty, and fit in the configured buffers. Otherwise both stored values are cleared.

- **Parameters**:
  - **pskIdent** The pre-shared key identity.
  - **psKey** The pre-shared key.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
