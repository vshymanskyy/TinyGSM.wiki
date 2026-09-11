---
title: TinyGsmESP32::GsmClientSecureESP32
---

# TinyGsmESP32::GsmClientSecureESP32 (class)

**Module:** **[TinyGsmESP32](class_tiny_gsm_e_s_p32.html)** **/** **[GsmClientESP32](class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.html)** **/** **[TinyGsmESP32::GsmClientSecureESP32](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.html)** **/**

Inner secure client.

`#include <src/TinyGsmClientESP32.h>`

Inherits from TinyGsmESP32::GsmClientESP32, GsmSecureClient, 

## Arduino Client interface



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[write](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)**( buf = ,  size = , ) override <br>Writes data out on the client using the modem send functionality. |
|  | **[available](class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)**() override <br>Get the number of bytes available for in the client&#x27;s receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip&#x27;s internal fifo (where supported). |
|  | **[read](class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)**( buf = ,  size = , ) override <br>Read data from the client&#x27;s receive buffer into a user provided buffer. |
|  | **[peek](class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)**() override <br>Peek at the next byte in the client&#x27;s receive buffer without removing it. |
|  | **[flush](class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)**() override <br>Flush the client&#x27;s send buffer (ie, wait for all data to be sent). |
|  | **[connected](class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)**() override <br>Check if the client is connected. |
|  | **[operator bool](class_gsm_client.md#a4674f613e683a4b56ff42ac673573089)**() override <br>Check if the client is connected (overrides operator bool). |

## Extended Client API




These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[remoteIP](class_gsm_client.md#aad926ad92b0e7754620e9ab249ad73e8)**() <br>Get the remote IP address of the connected client. |
|  | **[getMux](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)**() <br>Get the <strong>zero-indexed</strong> position of the client in the corresponding modem&#x27;s socket array. |
|  | **[getConnectionID](class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)**() <br>Get the number that the modem uses internally to identify the connection. In most cases, this is the same as the socket position. |
|  | **[beginWrite](class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)**( size = , ) <br>Begin writing to the modem client. |
|  | **[endWrite](class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)**( expected_size = 0, ) <br>Conclude a write to the module. |

## Client SSL configuration functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setSSLContextIndex](class_gsm_secure_client.md#a2bc46f89e3e2e15ddaf137a760e51e61)**( sslCtxIndex = , ) <br>Set the SSL context index or identifier to use for this connection. |
| virtual  | **[setSSLAuthMode](class_gsm_secure_client.md#a4b46715fbe03e7814302861c720ab022)**( mode = , ) <br>Set the SSL authorization mode to use for this connection. |
| virtual  | **[setSSLVersion](class_gsm_secure_client.md#a90fa586822a2848ef1c0799b5f86a72d)**( version = , ) <br>Set the SSL version to use for this connection. |

## Client PSK assignment functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setPSKTableName](class_gsm_secure_client.md#a64c8288ba08845f36933f2b551346d59)**( pskTableName = , ) <br>Set the PSK table name to use for this connection. |
| virtual  | **[setPSKTableName](class_gsm_secure_client.md#ada834301f0221d06538c70cbd84f378b)**( pskTableName = , ) <br>Set the PSK table name to use for this connection. |
| virtual  | **[setPreSharedKey](class_gsm_secure_client.md#aed7d395100a2c79405bb1aa75fea7b14)**( pskIdent = ,  psKey = , ) <br>Set the pre-shared key and identity to use for this connection. |
| virtual  | **[setPreSharedKey](class_gsm_secure_client.md#abba6fff24f0aa3d7e350a5d412c4906e)**( pskIdent = ,  psKey = , ) <br>Set the pre-shared key and identity to use for this connection. |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setCACertName](#a42e91f18bbc14382ed85c7b47a275f78)**( CAcertName = , ) override <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setCACertName](#a32e1d1e27579296741f813f45d332af2)**( CAcertName = , ) override <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setClientCertName](#ad9c08586db126da4abf93c3c23e77e06)**( clientCertName = , ) override <br>Set the client certificate name to use for this connection. |
| virtual  | **[setClientCertName](#a99804d2e4e0d05469cede3bccbb2751d)**( clientCertName = , ) override <br>Set the client certificate name to use for this connection. |
| virtual  | **[setPrivateKeyName](#a1eb13f9274a12f6ef989cb9595df772a)**( clientKeyName = , ) override <br>Set the client private key name to use for this connection. |
| virtual  | **[setPrivateKeyName](#ab1de7783baca0f9f1d6b782a8b18d30c)**( clientKeyName = , ) override <br>Set the client private key name to use for this connection. |
|  | **[setCACertificateNumber](#acce1cac0b6c1a928683c61b420591daa)**( certNumber = , ) <br>Set the CA certificate number to use for this connection. |
|  | **[setClientCertificateNumber](#a0d73c16880bfa94ea0cfb44b6b2b112f)**( certNumber = , ) <br>Set the client certificate number to use for this connection. |
|  | **[setPrivateKeyNumber](#a8b901f73d61a7ef18260809b7cb5a016)**( keyNumber = , ) <br>Set the client private key number to use for this connection. |
| virtual  | **[connect](#af17f605a4a14f702590843df26f332f2)**( host = ,  port = ,  timeout_s = , ) override <br>Connect to a server using a host name and port number, with a specified timeout. |
| virtual  | **[stop](#aa946e604e204c5b18fee5d8a32937413)**( maxWaitMs = , ) override <br>Close the client connection, with a specified maximum wait time for the operation. |
| virtual  | **[init](class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#a3dc3734e65a27388116c54598143ea31)**( modem = ,  mux = 0, ) override <br>Initialize the TCP client with a modem and optionally a multiplexing channel. |

## Public Functions Documentation

### functionsetCACertName
<a id="a42e91f18bbc14382ed85c7b47a275f78"></a>

```cpp
virtual  setCACertName( CAcertName = , ) override
```




> [!WARNING]
> The CA certificate name must be either "client_ca.0" or "client_ca.1".

- **Parameters**:
  - **CAcertName** The CA certificate name

### functionsetCACertName
<a id="a32e1d1e27579296741f813f45d332af2"></a>

```cpp
virtual  setCACertName( CAcertName = , ) override
```




> [!WARNING]
> The CA certificate name must be either "client_ca.0" or "client_ca.1".

- **Parameters**:
  - **CAcertName** The CA certificate name

### functionsetClientCertName
<a id="ad9c08586db126da4abf93c3c23e77e06"></a>

```cpp
virtual  setClientCertName( clientCertName = , ) override
```




> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1".



> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

- **Parameters**:
  - **clientCertName** The client certificate name

### functionsetClientCertName
<a id="a99804d2e4e0d05469cede3bccbb2751d"></a>

```cpp
virtual  setClientCertName( clientCertName = , ) override
```




> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1".



> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

- **Parameters**:
  - **clientCertName** The client certificate name

### functionsetPrivateKeyName
<a id="a1eb13f9274a12f6ef989cb9595df772a"></a>

```cpp
virtual  setPrivateKeyName( clientKeyName = , ) override
```




> [!WARNING]
> The private key name must be either "client_key.0" or "client_key.1".



> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

- **Parameters**:
  - **clientKeyName** The client private key name

### functionsetPrivateKeyName
<a id="ab1de7783baca0f9f1d6b782a8b18d30c"></a>

```cpp
virtual  setPrivateKeyName( clientKeyName = , ) override
```




> [!WARNING]
> The private key name must be either "client_key.0" or "client_key.1".



> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

- **Parameters**:
  - **clientKeyName** The client private key name

### functionsetCACertificateNumber
<a id="acce1cac0b6c1a928683c61b420591daa"></a>

```cpp
 setCACertificateNumber( certNumber = , )
```



- **Parameters**:
  - **certNumber** The CA certificate number, must be 0 or 1.

### functionsetClientCertificateNumber
<a id="a0d73c16880bfa94ea0cfb44b6b2b112f"></a>

```cpp
 setClientCertificateNumber( certNumber = , )
```




> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertificateNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a0d73c16880bfa94ea0cfb44b6b2b112f) or [setPrivateKeyNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a8b901f73d61a7ef18260809b7cb5a016) will set the other to the same number.

- **Parameters**:
  - **certNumber** The client certificate number, must be 0 or 1.

### functionsetPrivateKeyNumber
<a id="a8b901f73d61a7ef18260809b7cb5a016"></a>

```cpp
 setPrivateKeyNumber( keyNumber = , )
```




> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertificateNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a0d73c16880bfa94ea0cfb44b6b2b112f) or [setPrivateKeyNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a8b901f73d61a7ef18260809b7cb5a016) will set the other to the same number.

- **Parameters**:
  - **keyNumber** The client private key number, must be 0 or 1.

### functionconnect
<a id="af17f605a4a14f702590843df26f332f2"></a>

```cpp
virtual  connect( host = ,  port = ,  timeout_s = , ) override
```





> [!TIP]
> Every time you call the [connect()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#af17f605a4a14f702590843df26f332f2) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionstop
<a id="aa946e604e204c5b18fee5d8a32937413"></a>

```cpp
virtual  stop( maxWaitMs = , ) override
```


If there is modem remaining in the modem buffer before the connection is closed, it will be dumped and lost.



> [!NOTE]
> The max wait time is the time to give the modem to close the connection cleanly. If there is modem remaining in the modem buffer before the connection is closed, the total time before this function returns may be longer than the max wait time, as dumping the modem buffer may take additional time.

- **Parameters**:
  - **maxWaitMs** The maximum time to wait for the connection to close, in milliseconds.

### functioninit
<a id="a3dc3734e65a27388116c54598143ea31"></a>

```cpp
virtual  init( modem = ,  mux = 0, ) override
```





> [!NOTE]
> The ESP32 assigns the multiplexing channel number itself. The mux argument is only a preliminary placeholder used until the connection completes. Use the [getMux()](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0) function to get the assigned multiplexing channel number after a successful connection.

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **mux** The <strong>zero-indexed</strong> position of this client in the corresponding modem&#x27;s socket array. This is identical to the identifier the modem uses internally to identify the socket for the ESP32.
- **Return**: true if initialization was successful, false otherwise.

## Public Functions Documentation

### Arduino Client interface



#### functionwrite
<a id="a528d5a4c7d75a6951ec236b7b46fcedb"></a>

```cpp
 write( buf = ,  size = , ) override
```



- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

#### functionavailable
<a id="a5327499ee49bd0f7ca6ea292de7fe492"></a>

```cpp
 available() override
```



- **Return**: The number of bytes available in the client&#x27;s receive buffer.

#### functionread
<a id="a2cd9c417964981283684cdea7ac7d3c2"></a>

```cpp
 read( buf = ,  size = , ) override
```



- **Parameters**:
  - **buf** The buffer to read data into.
  - **size** The maximum number of bytes to read.
- **Return**: The number of bytes actually read.

#### functionpeek
<a id="aa684170a2aa623822ccc3d428568913e"></a>

```cpp
 peek() override
```



- **Return**: The next byte, or -1 if no data is available.

#### functionflush
<a id="ad7f9b8cf52f29a390fafc3003f1ecd99"></a>

```cpp
 flush() override
```



#### functionconnected
<a id="a5eb01b0909582692e00b07c41ec7bd22"></a>

```cpp
 connected() override
```



- **Return**: True if the client is connected, false otherwise.

#### functionoperator bool
<a id="a4674f613e683a4b56ff42ac673573089"></a>

```cpp
 operator bool() override
```



### Extended Client API




These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

#### functionremoteIP
<a id="aad926ad92b0e7754620e9ab249ad73e8"></a>

```cpp
 remoteIP()
```



- **Return**: The remote IP address as a String

#### functiongetMux
<a id="a9dc458d3a5eced0cfecdbdc72e06d6c0"></a>

```cpp
 getMux()
```



- **Return**: The socket position as a uint8_t

#### functiongetConnectionID
<a id="a198f6e1698d43841c3a1ab287bca914d"></a>

```cpp
 getConnectionID()
```



- **Return**: The internal connection number as a uint8_t

#### functionbeginWrite
<a id="a3faf91fd6a17294a5915ce57ac5bdc0d"></a>

```cpp
 beginWrite( size = , )
```


Use this to have the modem initiate a send data prompt which you can then fill using stream.write() commands. This is useful for sending large amounts of data in small chunks. It is analogous to the beginPublish() and endPublish() methods in PubSubClient.

- **Parameters**:
  - **size** The size of data to send. The maximum length varies by module
- **Return**: True if the module is ready to receive data to forward to the TCP connection.

#### functionendWrite
<a id="a36e18c3adb596ab7d299796e658f42a5"></a>

```cpp
 endWrite( expected_size = 0, )
```



- **Parameters**:
  - **expected_size** The size of data that should have been sent. If a non-zero value is given, the function will check that the module has sent the expected amount of data. Does not work on all modules.
- **Return**: True if the module has successfully sent the data to the TCP connection.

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
