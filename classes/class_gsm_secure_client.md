---
title: GsmSecureClient
---

# GsmSecureClient (class)

**Module:** **[GsmSecureClient](class_gsm_secure_client.html)** **/**

The secure client class


> [!NOTE]
> This is a base class for secure clients, but it is NOT an inner class of the [TinyGsmSSL](class_tiny_gsm_s_s_l.md) class.

`#include <src/TinyGsmSSL.tpp>`

Inherited by TinyGsmA7672X::GsmClientSecureA7672X, TinyGsmBG96::GsmClientSecureBG96, TinyGsmESP32::GsmClientSecureESP32, TinyGsmESP8266::GsmClientSecureESP8266, TinyGsmSim7000SSL::GsmClientSecureSim7000SSL, TinyGsmSim7080::GsmClientSecureSim7080, TinyGsmSim7600::GsmClientSecureSim7600, TinyGsmXBee::GsmClientSecureXBee, 

## Client SSL configuration functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setSSLContextIndex](#a2bc46f89e3e2e15ddaf137a760e51e61)**( sslCtxIndex = , ) <br>Set the SSL context index or identifier to use for this connection. |
| virtual  | **[setSSLAuthMode](#a4b46715fbe03e7814302861c720ab022)**( mode = , ) <br>Set the SSL authorization mode to use for this connection. |
| virtual  | **[setSSLVersion](#a90fa586822a2848ef1c0799b5f86a72d)**( version = , ) <br>Set the SSL version to use for this connection. |

## Client certificate assignment functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setCACertName](#a6e4efbb501cc444aa5533ac83e818660)**( CAcertName = , ) <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setCACertName](#a9c531872f5eea9ebb7d7242480af40e8)**( CAcertName = , ) <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setClientCertName](#ad748837d7cbd8094d19bf0db83d8c250)**( clientCertName = , ) <br>Set the client certificate name to use for this connection. |
| virtual  | **[setClientCertName](#a409325e292e26ca63477c9fb5a7012ce)**( clientCertName = , ) <br>Set the client certificate name to use for this connection. |
| virtual  | **[setPrivateKeyName](#a9c94b672781edf4f0ffbb474825ffa99)**( clientKeyName = , ) <br>Set the client private key name to use for this connection. |
| virtual  | **[setPrivateKeyName](#ad9aa73781d1ce7022242b4eda36a0c27)**( clientKeyName = , ) <br>Set the client private key name to use for this connection. |

## Client PSK assignment functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setPSKTableName](#a64c8288ba08845f36933f2b551346d59)**( pskTableName = , ) <br>Set the PSK table name to use for this connection. |
| virtual  | **[setPSKTableName](#ada834301f0221d06538c70cbd84f378b)**( pskTableName = , ) <br>Set the PSK table name to use for this connection. |
| virtual  | **[setPreSharedKey](#aed7d395100a2c79405bb1aa75fea7b14)**( pskIdent = ,  psKey = , ) <br>Set the pre-shared key and identity to use for this connection. |
| virtual  | **[setPreSharedKey](#abba6fff24f0aa3d7e350a5d412c4906e)**( pskIdent = ,  psKey = , ) <br>Set the pre-shared key and identity to use for this connection. |

## Public Functions Documentation

### Client SSL configuration functions



#### functionsetSSLContextIndex
<a id="a2bc46f89e3e2e15ddaf137a760e51e61"></a>

```cpp
virtual  setSSLContextIndex( sslCtxIndex = , )
```




> [!IMPORTANT]
> The SSL context index set here must be **exactly what the modem will use as the context identifier within AT commands**. Use whatever indexing the modem uses. This library will **not** adjust or validate the index for you. If unspecified, this library will use [TINY_GSM_DEFAULT_SSL_CTX](../files/_tiny_gsm_s_s_l_8tpp.md#a10d35708942586581bbce94e1838039f).



> [!NOTE]
> This is not the same as the position of the client in the modem's socket array (the mux) or the connection identifier. The context index is a separate identifier used by the modem to manage groups of SSL settings.

- **Parameters**:
  - **sslCtxIndex** The SSL context index

#### functionsetSSLAuthMode
<a id="a4b46715fbe03e7814302861c720ab022"></a>

```cpp
virtual  setSSLAuthMode( mode = , )
```



- **Parameters**:
  - **mode** The SSL authorization mode

#### functionsetSSLVersion
<a id="a90fa586822a2848ef1c0799b5f86a72d"></a>

```cpp
virtual  setSSLVersion( version = , )
```



- **Parameters**:
  - **version** The SSL version

### Client certificate assignment functions



#### functionsetCACertName
<a id="a6e4efbb501cc444aa5533ac83e818660"></a>

```cpp
virtual  setCACertName( CAcertName = , )
```



- **Parameters**:
  - **CAcertName** The CA certificate name

#### functionsetCACertName
<a id="a9c531872f5eea9ebb7d7242480af40e8"></a>

```cpp
virtual  setCACertName( CAcertName = , )
```



- **Parameters**:
  - **CAcertName** The CA certificate name

#### functionsetClientCertName
<a id="ad748837d7cbd8094d19bf0db83d8c250"></a>

```cpp
virtual  setClientCertName( clientCertName = , )
```



- **Parameters**:
  - **clientCertName** The client certificate name

#### functionsetClientCertName
<a id="a409325e292e26ca63477c9fb5a7012ce"></a>

```cpp
virtual  setClientCertName( clientCertName = , )
```



- **Parameters**:
  - **clientCertName** The client certificate name

#### functionsetPrivateKeyName
<a id="a9c94b672781edf4f0ffbb474825ffa99"></a>

```cpp
virtual  setPrivateKeyName( clientKeyName = , )
```



- **Parameters**:
  - **clientKeyName** The client private key name

#### functionsetPrivateKeyName
<a id="ad9aa73781d1ce7022242b4eda36a0c27"></a>

```cpp
virtual  setPrivateKeyName( clientKeyName = , )
```



- **Parameters**:
  - **clientKeyName** The client private key name

### Client PSK assignment functions



#### functionsetPSKTableName
<a id="a64c8288ba08845f36933f2b551346d59"></a>

```cpp
virtual  setPSKTableName( pskTableName = , )
```



- **Parameters**:
  - **pskTableName** The PSK table name

#### functionsetPSKTableName
<a id="ada834301f0221d06538c70cbd84f378b"></a>

```cpp
virtual  setPSKTableName( pskTableName = , )
```



- **Parameters**:
  - **pskTableName** The PSK table name

#### functionsetPreSharedKey
<a id="aed7d395100a2c79405bb1aa75fea7b14"></a>

```cpp
virtual  setPreSharedKey( pskIdent = ,  psKey = , )
```



- **Parameters**:
  - **pskIdent** The pre-shared key identity (also called the identity hint or just hint)
  - **psKey** The pre-shared key

#### functionsetPreSharedKey
<a id="abba6fff24f0aa3d7e350a5d412c4906e"></a>

```cpp
virtual  setPreSharedKey( pskIdent = ,  psKey = , )
```



- **Parameters**:
  - **pskIdent** The pre-shared key identity (also called the identity hint or just hint)
  - **psKey** The pre-shared key

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
