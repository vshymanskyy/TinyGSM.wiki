<!--
---
title: "GsmSecureContext"
description: "Modem-owned SSL context configuration with application-owned storage."
id: "class_gsm_secure_context"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmSSL.tpp"
source_line: 606
generated_at: "2026-11-13"
---
-->

# GsmSecureContext (class)

**Module:** **[GsmSecureContext](class_gsm_secure_context.html)**
Modem-owned SSL context configuration with application-owned storage.

A context registers itself with one hardware SSL context slot in a modem. The application must keep the context alive while any secure client may use its index. The modem must outlive every context and client attached to it. Copying is disabled because each registered object has unique ownership of its registry slot.

`#include <src/mixins/TinyGsmSSL.tpp>`

## Secure context constructors and initialization

| | Name |
| --- | --- |
| | **[GsmSecureContext](#a310fc40e4eb58595914b9d4456310842)**()<br>Create an unattached SSL context with default settings. |
| | **[GsmSecureContext](#ac8aa16c9578d7a595d5fb6c2ea1a5036)**(modemType & modem, uint8_t contextIndex = 0)<br>Create and attach an SSL context to a modem context slot. |
| | **[GsmSecureContext](#a865dcc6510232a942797cf717a188e26)**(modemType & modem, int contextIndex)<br>Create and attach an SSL context using an integer context index. |
| | **[GsmSecureContext](#a3f3453a570d9221718bade43e884bff3)**(modemType & modem, [SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>, const char \* CAcertName = nullptr, const char \* clientCertName = nullptr, const char \* clientKeyName = nullptr)<br>Create an SSL context with certificate authentication settings. |
| | **[GsmSecureContext](#a61e9ca6580cd47a9378291462dd11176)**(modemType & modem, uint8_t contextIndex, [SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) sslAuthMode, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>, const char \* CAcertName = nullptr, const char \* clientCertName = nullptr, const char \* clientKeyName = nullptr)<br>Create an SSL context with certificate authentication and explicit context index. |
| | **[GsmSecureContext](#a92fca4c3d1fb6ba00f53bdaf97321523)**(modemType & modem, const char \* pskIdent, const char \* psKey, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)<br>Create an SSL context with pre-shared key (PSK) settings. |
| | **[GsmSecureContext](#a43b119d69088d2fde0173f4b5442c830)**(modemType & modem, uint8_t contextIndex, const char \* pskIdent, const char \* psKey, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)<br>Create an SSL context with PSK and explicit context index. |
| | **[GsmSecureContext](#a24c0d01497053591f30cf1b5a53215b1)**(modemType & modem, const char \* pskTableName, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)<br>Create an SSL context with PSK table name. |
| | **[GsmSecureContext](#a606c397b41eab46c506c12a6109d86fd)**(modemType & modem, uint8_t contextIndex, const char \* pskTableName, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)<br>Create an SSL context with PSK table and explicit context index. |
| | **[GsmSecureContext](#a6289b24cc1e2e97a56c2ac3aac6c9821)**(modemType & modem, int contextIndex, const char \* pskTableName, [SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)<br>Create an SSL context with a PSK table and integer context index. |
| | **[~GsmSecureContext](#a7a97b3edd8de61ef01b67dc230f082ef)**()<br>Unregister this context from its modem. |
| bool | **[init](#a7fd3e1e27d2b1e665c634524e4128023)**(modemType \* modem, uint8_t contextIndex = 0, bool strictAttach = true)<br>Attach or reattach this object to a modem SSL context slot. |

## Secure context configuration functions

| | Name |
| --- | --- |
| void | **[setSSLAuthMode](#a83dfa7bb8b4a87131efa413e736fb0b7)**([SSLAuthMode](_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) mode)<br>Set the SSL authentication mode. |
| void | **[setSSLVersion](#a908d057993bfe10242450841b4fbaf41)**([SSLVersion](_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) version)<br>Set the SSL/TLS protocol version. |

## Secure context certificate assignment functions

| | Name |
| --- | --- |
| void | **[setCACertName](#a2d4559db82c00341d6a6da5f16efa7f0)**(const char \* CAcertName)<br>Set or clear the CA certificate file name. |
| void | **[setCACertName](#a86165d21fdaa734b85c8abe475d97b32)**(const String & CAcertName)<br>Set or clear the CA certificate file name. |
| void | **[setClientCredentials](#a5a9b2d1c62d8ead4d77e59d92d32e206)**(const char \* clientCertName, const char \* clientKeyName)<br>Set or clear the client certificate and private key. |
| void | **[setClientCredentials](#a4fa4b1f5f808ff415e2ce8d690b677a7)**(const String & clientCertName, const String & clientKeyName)<br>Set or clear the client certificate and private key. |

## Secure context PSK assignment functions

| | Name |
| --- | --- |
| void | **[setPSKTableName](#a8ebb32a5e43f68c78d870d0292296503)**(const char \* pskTableName)<br>Set or clear the PSK table file name. |
| void | **[setPSKTableName](#a1c6ab7ee6482ea3eb205c4390e76ebe6)**(const String & pskTableName)<br>Set or clear the PSK table file name. |
| void | **[setPreSharedKey](#ac352727e01f6988e25f5ffc740a0c4ce)**(const char \* pskIdent, const char \* psKey)<br>Set or clear a pre-shared key identity and key. |
| void | **[setPreSharedKey](#ab18a08cdd05b57ba0b62c9032a046a17)**(const String & pskIdent, const String & psKey)<br>Set or clear a pre-shared key identity and key. |

## Public Functions

| | Name |
| --- | --- |
| bool | **[isAttached](#a9dc81138f8352b3d99ac71ca2e37be75)**()<br>Check whether this context is registered with a modem. |
| void | **[detach](#a708b5907477f7be792ee54ba150574b9)**()<br>Detach this context from its modem SSL context slot. |
| uint8_t | **[getSSLContextIndex](#ab51b6e334d3bd90ebd5484a051e50371)**()<br>Get the hardware SSL context index. |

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

#### function GsmSecureContext()

<a id="a310fc40e4eb58595914b9d4456310842"></a>&#8203;

```cpp
 GsmSecureContext()
```

#### function GsmSecureContext(modemType &, uint8_t)

<a id="ac8aa16c9578d7a595d5fb6c2ea1a5036"></a>&#8203;

```cpp
 GsmSecureContext(modemType & modem, uint8_t contextIndex = 0)
```

Use [isAttached()](class_gsm_secure_context.md#a9dc81138f8352b3d99ac71ca2e37be75) to determine whether registration succeeded.

- **Parameters**:
  - **modem** The modem that owns the hardware SSL context.
  - **contextIndex** The zero-based hardware SSL context index.

#### function GsmSecureContext(modemType &, int)

<a id="a865dcc6510232a942797cf717a188e26"></a>&#8203;

```cpp
 GsmSecureContext(modemType & modem, int contextIndex)
```

- **Parameters**:
  - **modem** The modem that owns the hardware SSL context.
  - **contextIndex** The zero-based hardware SSL context index.

#### function GsmSecureContext(modemType &, SSLAuthMode, SSLVersion, const char \*, const char \*, const char \*)

<a id="a3f3453a570d9221718bade43e884bff3"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, SSLAuthMode sslAuthMode, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>, const char * CAcertName = nullptr, const char * clientCertName = nullptr, const char * clientKeyName = nullptr)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **sslAuthMode** The SSL authentication mode
  - **sslVersion** The SSL/TLS version (default: TLS1_2)
  - **CAcertName** The name of the CA certificate file
  - **clientCertName** The name of the client certificate file
  - **clientKeyName** The name of the client key file

#### function GsmSecureContext(modemType &, uint8_t, SSLAuthMode, SSLVersion, const char \*, const char \*, const char \*)

<a id="a61e9ca6580cd47a9378291462dd11176"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, uint8_t contextIndex, SSLAuthMode sslAuthMode, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>, const char * CAcertName = nullptr, const char * clientCertName = nullptr, const char * clientKeyName = nullptr)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **contextIndex** The SSL context index
  - **sslAuthMode** The SSL authentication mode
  - **sslVersion** The SSL/TLS version (default: TLS1_2)
  - **CAcertName** The name of the CA certificate file
  - **clientCertName** The name of the client certificate file
  - **clientKeyName** The name of the client key file

#### function GsmSecureContext(modemType &, const char \*, const char \*, SSLVersion)

<a id="a92fca4c3d1fb6ba00f53bdaf97321523"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, const char * pskIdent, const char * psKey, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **pskIdent** The PSK identity/hint
  - **psKey** The pre-shared key
  - **sslVersion** The SSL/TLS version (default: TLS1_2)

#### function GsmSecureContext(modemType &, uint8_t, const char \*, const char \*, SSLVersion)

<a id="a43b119d69088d2fde0173f4b5442c830"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, uint8_t contextIndex, const char * pskIdent, const char * psKey, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **contextIndex** The SSL context index
  - **pskIdent** The PSK identity/hint
  - **psKey** The pre-shared key
  - **sslVersion** The SSL/TLS version (default: TLS1_2)

#### function GsmSecureContext(modemType &, const char \*, SSLVersion)

<a id="a24c0d01497053591f30cf1b5a53215b1"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, const char * pskTableName, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **pskTableName** The name of the PSK table file
  - **sslVersion** The SSL/TLS version (default: TLS1_2)

#### function GsmSecureContext(modemType &, uint8_t, const char \*, SSLVersion)

<a id="a606c397b41eab46c506c12a6109d86fd"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, uint8_t contextIndex, const char * pskTableName, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **contextIndex** The SSL context index
  - **pskTableName** The name of the PSK table file
  - **sslVersion** The SSL/TLS version (default: TLS1_2)

#### function GsmSecureContext(modemType &, int, const char \*, SSLVersion)

<a id="a6289b24cc1e2e97a56c2ac3aac6c9821"></a>&#8203;

```cpp
explicit  GsmSecureContext(modemType & modem, int contextIndex, const char * pskTableName, SSLVersion sslVersion = <a href="_tiny_gsm_s_s_l_8tpp.html#a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862" class="m-doc">SSLVersion::<wbr />TLS1_2</a>)
```

- **Parameters**:
  - **modem** The modem that owns the SSL contexts
  - **contextIndex** The SSL context index
  - **pskTableName** The name of the PSK table file
  - **sslVersion** The SSL/TLS version (default: TLS1_2)

#### function ~GsmSecureContext()

<a id="a7a97b3edd8de61ef01b67dc230f082ef"></a>&#8203;

```cpp
 ~GsmSecureContext()
```

#### function init(modemType \*, uint8_t, bool)

<a id="a7fd3e1e27d2b1e665c634524e4128023"></a>&#8203;

```cpp
bool init(modemType * modem, uint8_t contextIndex = 0, bool strictAttach = true)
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

#### function setCACertName(const String &)

<a id="a86165d21fdaa734b85c8abe475d97b32"></a>&#8203;

```cpp
void setCACertName(const String & CAcertName)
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

#### function setClientCredentials(const String &, const String &)

<a id="a4fa4b1f5f808ff415e2ce8d690b677a7"></a>&#8203;

```cpp
void setClientCredentials(const String & clientCertName, const String & clientKeyName)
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

#### function setPSKTableName(const String &)

<a id="a1c6ab7ee6482ea3eb205c4390e76ebe6"></a>&#8203;

```cpp
void setPSKTableName(const String & pskTableName)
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

#### function setPreSharedKey(const String &, const String &)

<a id="ab18a08cdd05b57ba0b62c9032a046a17"></a>&#8203;

```cpp
void setPreSharedKey(const String & pskIdent, const String & psKey)
```

Both values are stored only when both are non-null, non-empty, and fit in the configured buffers. Otherwise both stored values are cleared.

- **Parameters**:
  - **pskIdent** The pre-shared key identity.
  - **psKey** The pre-shared key.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
