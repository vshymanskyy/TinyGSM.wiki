<!--
---
title: "TinyGsmESP32::GsmSecureContextESP32"
description: "Inner secure context."
id: "class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/modems/TinyGsmClientESP32.h"
source_line: 268
generated_at: "2026-11-13"
---
-->

# TinyGsmESP32::GsmSecureContextESP32 (class)

**Module:** **[TinyGsmESP32](class_tiny_gsm_e_s_p32.html)** **/** **[GsmSecureContextESP32](class_tiny_gsm_e_s_p32_1_1_gsm_secure_context_e_s_p32.html)**
Inner secure context.

`#include <src/modems/TinyGsmClientESP32.h>`

Inherits from GsmSecureContext&lt;TinyGsmESP32, TinyGsmESP32SslConfig&gt;

## Secure context constructors and initialization

| | Name |
| --- | --- |
| bool | **[init](class_gsm_secure_context.md#a7fd3e1e27d2b1e665c634524e4128023)**([TinyGsmESP32](class_tiny_gsm_e_s_p32.md) \* modem, uint8_t contextIndex = 0, bool strictAttach = true)<br>Attach or reattach this object to a modem SSL context slot. |

## Secure context configuration functions

| | Name |
| --- | --- |
| void | **[setSSLAuthMode](class_gsm_secure_context.md#a83dfa7bb8b4a87131efa413e736fb0b7)**([SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) mode)<br>Set the SSL authentication mode. |
| void | **[setSSLVersion](class_gsm_secure_context.md#a908d057993bfe10242450841b4fbaf41)**([SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) version)<br>Set the SSL/TLS protocol version. |

## Secure context PSK assignment functions

| | Name |
| --- | --- |
| void | **[setPSKTableName](class_gsm_secure_context.md#a8ebb32a5e43f68c78d870d0292296503)**(const char \* pskTableName)<br>Set or clear the PSK table file name. |
| void | **[setPreSharedKey](class_gsm_secure_context.md#ac352727e01f6988e25f5ffc740a0c4ce)**(const char \* pskIdent, const char \* psKey)<br>Set or clear a pre-shared key identity and key. |

## Public Functions

| | Name |
| --- | --- |
| void | **[setCACertName](#a35b9a4a758fccc63998fbf8fbfd5e400)**(const char \* CAcertName)<br>Set or clear the CA certificate name. |
| void | **[setCACertName](#a66d32ea011cbc299238c587b0d37b7e8)**(const String & CAcertName)<br>Set or clear the CA certificate name. |
| void | **[setClientCredentials](#a5927c01480ae2032700b57fa9903eeeb)**(const char \* clientCertName, const char \* clientKeyName)<br>Set or clear the client certificate and private key names. |
| void | **[setClientCredentials](#a513b380739a3140e36ef449c5039e47f)**(const String & clientCertName, const String & clientKeyName)<br>Set or clear the client certificate and private key names. |
| void | **[setCACertificateNumber](#afaa2424f0ddf603907db2ee91411e6ce)**(uint8_t certNumber)<br>Set the CA certificate number to use for this connection. |
| void | **[setClientCredentialNumber](#a5e5ffc8996c6d33a770af072b0eb45b5)**(uint8_t certNumber)<br>Set the client certificate number to use for this connection. |
| bool | **[isAttached](class_gsm_secure_context.md#a9dc81138f8352b3d99ac71ca2e37be75)**()<br>Check whether this context is registered with a modem. |
| void | **[detach](class_gsm_secure_context.md#a708b5907477f7be792ee54ba150574b9)**()<br>Detach this context from its modem SSL context slot. |
| uint8_t | **[getSSLContextIndex](class_gsm_secure_context.md#ab51b6e334d3bd90ebd5484a051e50371)**()<br>Get the hardware SSL context index. |

## Public Functions Documentation

### function setCACertName(const char \*)

<a id="a35b9a4a758fccc63998fbf8fbfd5e400"></a>&#8203;

```cpp
void setCACertName(const char * CAcertName)
```

> [!WARNING]
> The CA certificate name must be either "client_ca.0" or "client_ca.1".

<!-- end alert -->

- **Parameters**:
  - **CAcertName** The CA certificate file name.

### function setCACertName(const String &)

<a id="a66d32ea011cbc299238c587b0d37b7e8"></a>&#8203;

```cpp
void setCACertName(const String & CAcertName)
```

- **Parameters**:
  - **CAcertName** The CA certificate file name.

### function setClientCredentials(const char \*, const char \*)

<a id="a5927c01480ae2032700b57fa9903eeeb"></a>&#8203;

```cpp
void setClientCredentials(const char * clientCertName, const char * clientKeyName)
```

> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1", and the private key name must be either "client_key.0" or "client_key.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection.

<!-- end alert -->

- **Parameters**:
  - **clientCertName** The client certificate file name.
  - **clientKeyName** The matching private-key file name.

### function setClientCredentials(const String &, const String &)

<a id="a513b380739a3140e36ef449c5039e47f"></a>&#8203;

```cpp
void setClientCredentials(const String & clientCertName, const String & clientKeyName)
```

> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1", and the private key name must be either "client_key.0" or "client_key.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection.

<!-- end alert -->

- **Parameters**:
  - **clientCertName** The client certificate file name.
  - **clientKeyName** The matching private-key file name.

### function setCACertificateNumber(uint8_t)

<a id="afaa2424f0ddf603907db2ee91411e6ce"></a>&#8203;

```cpp
void setCACertificateNumber(uint8_t certNumber)
```

- **Parameters**:
  - **certNumber** The CA certificate number, must be 0 or 1.

### function setClientCredentialNumber(uint8_t)

<a id="a5e5ffc8996c6d33a770af072b0eb45b5"></a>&#8203;

```cpp
void setClientCredentialNumber(uint8_t certNumber)
```

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection.

<!-- end alert -->

- **Parameters**:
  - **certNumber** The client certificate number, must be 0 or 1.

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

#### function init(TinyGsmESP32 \*, uint8_t, bool)

<a id="a7fd3e1e27d2b1e665c634524e4128023"></a>&#8203;

```cpp
bool init(TinyGsmESP32 * modem, uint8_t contextIndex = 0, bool strictAttach = true)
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
