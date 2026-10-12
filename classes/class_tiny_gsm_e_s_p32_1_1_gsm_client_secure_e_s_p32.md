---
title: "TinyGsmESP32::GsmClientSecureESP32"
description: "Inner secure client."
id: "class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32"
kind: "class"
project: "TinyGSM"
version: "0.12.0"
source_file: "src/TinyGsmClientESP32.h"
source_line: 270
generated_at: "2026-10-02"
---

# TinyGsmESP32::GsmClientSecureESP32 (class)

**Module:** **[TinyGsmESP32](class_tiny_gsm_e_s_p32.html)** **/** **[GsmClientESP32](class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.html)** **/** **[TinyGsmESP32::GsmClientSecureESP32](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.html)**
Inner secure client.

`#include <src/TinyGsmClientESP32.h>`

Inherits from TinyGsmESP32::GsmClientESP32, GsmSecureClient

## Arduino Client interface

| | Name |
| --- | --- |
| *override*<br>size_t | **[write](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)**(const uint8_t \* buf, size_t size)<br>Writes data out on the client using the modem send functionality. |
| *override*<br>int | **[available](class_gsm_client.md#a5327499ee49bd0f7ca6ea292de7fe492)**()<br>Get the number of bytes available for in the client's receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip's internal fifo (where supported). |
| *override*<br>int | **[read](class_gsm_client.md#a2cd9c417964981283684cdea7ac7d3c2)**(uint8_t \* buf, size_t size)<br>Read data from the client's receive buffer into a user provided buffer. |
| *override*<br>int | **[peek](class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)**()<br>Peek at the next byte in the client's receive buffer without removing it. |
| *override*<br>void | **[flush](class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)**()<br>Flush the client's send buffer (ie, wait for all data to be sent). |
| *override*<br>uint8_t | **[connected](class_gsm_client.md#a5eb01b0909582692e00b07c41ec7bd22)**()<br>Check if the client is connected. |
| *override*<br> | **[operator bool](class_gsm_client.md#a4674f613e683a4b56ff42ac673573089)**()<br>Check if the client is connected (overrides operator bool). |

## Extended Client API

These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

| | Name |
| --- | --- |
| String | **[remoteIP](class_gsm_client.md#aad926ad92b0e7754620e9ab249ad73e8)**()<br>Get the remote IP address of the connected client. |
| uint8_t | **[getMux](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)**()<br>Get the **zero-indexed** position of the client in the corresponding modem&#x27;s socket array. |
| uint8_t | **[getConnectionID](class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)**()<br>Get the number that the modem uses internally to identify the connection. In most cases, this is the same as the socket position. |
| bool | **[beginWrite](class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)**(uint16_t size)<br>Begin writing to the modem client. |
| bool | **[endWrite](class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)**(uint16_t expected_size = 0)<br>Conclude a write to the module. |

## Client SSL configuration functions

| | Name |
| --- | --- |
| *virtual*<br>void | **[setSSLContextIndex](class_gsm_secure_client.md#a2bc46f89e3e2e15ddaf137a760e51e61)**(uint8_t sslCtxIndex)<br>Set the SSL context index or identifier to use for this connection. |
| *virtual*<br>void | **[setSSLAuthMode](class_gsm_secure_client.md#a4b46715fbe03e7814302861c720ab022)**([SSLAuthMode](../files/_tiny_gsm_s_s_l_8tpp.md#ae4aaaef78c1c56ea03b96c5d9fbc7de6) mode)<br>Set the SSL authorization mode to use for this connection. |
| *virtual*<br>void | **[setSSLVersion](class_gsm_secure_client.md#a90fa586822a2848ef1c0799b5f86a72d)**([SSLVersion](../files/_tiny_gsm_s_s_l_8tpp.md#a4cec5319261492fb0afbc8c3aded7055) version)<br>Set the SSL version to use for this connection. |

## Client PSK assignment functions

| | Name |
| --- | --- |
| *virtual*<br>void | **[setPSKTableName](class_gsm_secure_client.md#a64c8288ba08845f36933f2b551346d59)**(const char \* pskTableName)<br>Set the PSK table name to use for this connection. |
| *virtual*<br>void | **[setPSKTableName](class_gsm_secure_client.md#ada834301f0221d06538c70cbd84f378b)**(const String & pskTableName)<br>Set the PSK table name to use for this connection. |
| *virtual*<br>void | **[setPreSharedKey](class_gsm_secure_client.md#aed7d395100a2c79405bb1aa75fea7b14)**(const char \* pskIdent, const char \* psKey)<br>Set the pre-shared key and identity to use for this connection. |
| *virtual*<br>void | **[setPreSharedKey](class_gsm_secure_client.md#abba6fff24f0aa3d7e350a5d412c4906e)**(const String & pskIdent, const String & psKey)<br>Set the pre-shared key and identity to use for this connection. |

## Public Functions

| | Name |
| --- | --- |
| *virtual*<br>*override*<br>void | **[setCACertName](#a42e91f18bbc14382ed85c7b47a275f78)**(const char \* CAcertName)<br>Set the CA certificate name to use for this connection. |
| *virtual*<br>*override*<br>void | **[setCACertName](#a32e1d1e27579296741f813f45d332af2)**(const String & CAcertName)<br>Set the CA certificate name to use for this connection. |
| *virtual*<br>*override*<br>void | **[setClientCertName](#ad9c08586db126da4abf93c3c23e77e06)**(const char \* clientCertName)<br>Set the client certificate name to use for this connection. |
| *virtual*<br>*override*<br>void | **[setClientCertName](#a99804d2e4e0d05469cede3bccbb2751d)**(const String & clientCertName)<br>Set the client certificate name to use for this connection. |
| *virtual*<br>*override*<br>void | **[setPrivateKeyName](#a1eb13f9274a12f6ef989cb9595df772a)**(const char \* clientKeyName)<br>Set the client private key name to use for this connection. |
| *virtual*<br>*override*<br>void | **[setPrivateKeyName](#ab1de7783baca0f9f1d6b782a8b18d30c)**(const String & clientKeyName)<br>Set the client private key name to use for this connection. |
| void | **[setCACertificateNumber](#acce1cac0b6c1a928683c61b420591daa)**(uint8_t certNumber)<br>Set the CA certificate number to use for this connection. |
| void | **[setClientCertificateNumber](#a0d73c16880bfa94ea0cfb44b6b2b112f)**(uint8_t certNumber)<br>Set the client certificate number to use for this connection. |
| void | **[setPrivateKeyNumber](#a8b901f73d61a7ef18260809b7cb5a016)**(uint8_t keyNumber)<br>Set the client private key number to use for this connection. |
| *virtual*<br>*override*<br>int | **[connect](#af17f605a4a14f702590843df26f332f2)**(const char \* host, uint16_t port, int timeout_s)<br>Connect to a server using a host name and port number, with a specified timeout. |
| *virtual*<br>*override*<br>void | **[stop](#aa946e604e204c5b18fee5d8a32937413)**(uint32_t maxWaitMs)<br>Close the client connection, with a specified maximum wait time for the operation. |
| *virtual*<br>*override*<br>bool | **[init](class_tiny_gsm_e_s_p32_1_1_gsm_client_e_s_p32.md#a3dc3734e65a27388116c54598143ea31)**([TinyGsmESP32](class_tiny_gsm_e_s_p32.md) \* modem, uint8_t mux = 0)<br>Initialize the TCP client with a modem and optionally a multiplexing channel. |

## Public Functions Documentation

### function setCACertName(const char \*)

<a id="a42e91f18bbc14382ed85c7b47a275f78"></a>&#8203;

```cpp
virtual void setCACertName(const char * CAcertName) override
```

> [!WARNING]
> The CA certificate name must be either "client_ca.0" or "client_ca.1".

<!-- end alert -->

- **Parameters**:
  - **CAcertName** The CA certificate name

### function setCACertName(const String &)

<a id="a32e1d1e27579296741f813f45d332af2"></a>&#8203;

```cpp
virtual void setCACertName(const String & CAcertName) override
```

> [!WARNING]
> The CA certificate name must be either "client_ca.0" or "client_ca.1".

<!-- end alert -->

- **Parameters**:
  - **CAcertName** The CA certificate name

### function setClientCertName(const char \*)

<a id="ad9c08586db126da4abf93c3c23e77e06"></a>&#8203;

```cpp
virtual void setClientCertName(const char * clientCertName) override
```

> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

<!-- end alert -->

- **Parameters**:
  - **clientCertName** The client certificate name

### function setClientCertName(const String &)

<a id="a99804d2e4e0d05469cede3bccbb2751d"></a>&#8203;

```cpp
virtual void setClientCertName(const String & clientCertName) override
```

> [!WARNING]
> The client certificate name must be either "client_cert.0" or "client_cert.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

<!-- end alert -->

- **Parameters**:
  - **clientCertName** The client certificate name

### function setPrivateKeyName(const char \*)

<a id="a1eb13f9274a12f6ef989cb9595df772a"></a>&#8203;

```cpp
virtual void setPrivateKeyName(const char * clientKeyName) override
```

> [!WARNING]
> The private key name must be either "client_key.0" or "client_key.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

<!-- end alert -->

- **Parameters**:
  - **clientKeyName** The client private key name

### function setPrivateKeyName(const String &)

<a id="ab1de7783baca0f9f1d6b782a8b18d30c"></a>&#8203;

```cpp
virtual void setPrivateKeyName(const String & clientKeyName) override
```

> [!WARNING]
> The private key name must be either "client_key.0" or "client_key.1".

<!-- end alert -->

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#ad9c08586db126da4abf93c3c23e77e06) or [setPrivateKeyName()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a1eb13f9274a12f6ef989cb9595df772a) will set the other to the equivalent name with the same number.

<!-- end alert -->

- **Parameters**:
  - **clientKeyName** The client private key name

### function setCACertificateNumber(uint8_t)

<a id="acce1cac0b6c1a928683c61b420591daa"></a>&#8203;

```cpp
void setCACertificateNumber(uint8_t certNumber)
```

- **Parameters**:
  - **certNumber** The CA certificate number, must be 0 or 1.

### function setClientCertificateNumber(uint8_t)

<a id="a0d73c16880bfa94ea0cfb44b6b2b112f"></a>&#8203;

```cpp
void setClientCertificateNumber(uint8_t certNumber)
```

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertificateNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a0d73c16880bfa94ea0cfb44b6b2b112f) or [setPrivateKeyNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a8b901f73d61a7ef18260809b7cb5a016) will set the other to the same number.

<!-- end alert -->

- **Parameters**:
  - **certNumber** The client certificate number, must be 0 or 1.

### function setPrivateKeyNumber(uint8_t)

<a id="a8b901f73d61a7ef18260809b7cb5a016"></a>&#8203;

```cpp
void setPrivateKeyNumber(uint8_t keyNumber)
```

> [!NOTE]
> The client certificate number and the client private key number must be the same for a given connection. Calling either [setClientCertificateNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a0d73c16880bfa94ea0cfb44b6b2b112f) or [setPrivateKeyNumber()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#a8b901f73d61a7ef18260809b7cb5a016) will set the other to the same number.

<!-- end alert -->

- **Parameters**:
  - **keyNumber** The client private key number, must be 0 or 1.

### function connect(const char \*, uint16_t, int)

<a id="af17f605a4a14f702590843df26f332f2"></a>&#8203;

```cpp
virtual int connect(const char * host, uint16_t port, int timeout_s) override
```

> [!TIP]
> Every time you call the [connect()](class_tiny_gsm_e_s_p32_1_1_gsm_client_secure_e_s_p32.md#af17f605a4a14f702590843df26f332f2) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.

<!-- end alert -->

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### function stop(uint32_t)

<a id="aa946e604e204c5b18fee5d8a32937413"></a>&#8203;

```cpp
virtual void stop(uint32_t maxWaitMs) override
```

If there is modem remaining in the modem buffer before the connection is closed, it will be dumped and lost.

> [!NOTE]
> The max wait time is the time to give the modem to close the connection cleanly. If there is modem remaining in the modem buffer before the connection is closed, the total time before this function returns may be longer than the max wait time, as dumping the modem buffer may take additional time.

<!-- end alert -->

- **Parameters**:
  - **maxWaitMs** The maximum time to wait for the connection to close, in milliseconds.

### function init(TinyGsmESP32 \*, uint8_t)

<a id="a3dc3734e65a27388116c54598143ea31"></a>&#8203;

```cpp
virtual bool init(TinyGsmESP32 * modem, uint8_t mux = 0) override
```

> [!NOTE]
> The ESP32 assigns the multiplexing channel number itself. The mux argument is only a preliminary placeholder used until the connection completes. Use the [getMux()](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0) function to get the assigned multiplexing channel number after a successful connection.

<!-- end alert -->

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **mux** The **zero-indexed** position of this client in the corresponding modem&#x27;s socket array. This is identical to the identifier the modem uses internally to identify the socket for the ESP32.
- **Return**: true if initialization was successful, false otherwise.

## Public Functions Documentation

### Arduino Client interface

#### function write(const uint8_t \*, size_t)

<a id="a528d5a4c7d75a6951ec236b7b46fcedb"></a>&#8203;

```cpp
size_t write(const uint8_t * buf, size_t size) override
```

- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

#### function available()

<a id="a5327499ee49bd0f7ca6ea292de7fe492"></a>&#8203;

```cpp
int available() override
```

- **Return**: The number of bytes available in the client&#x27;s receive buffer.

#### function read(uint8_t \*, size_t)

<a id="a2cd9c417964981283684cdea7ac7d3c2"></a>&#8203;

```cpp
int read(uint8_t * buf, size_t size) override
```

- **Parameters**:
  - **buf** The buffer to read data into.
  - **size** The maximum number of bytes to read.
- **Return**: The number of bytes actually read.

#### function peek()

<a id="aa684170a2aa623822ccc3d428568913e"></a>&#8203;

```cpp
int peek() override
```

- **Return**: The next byte, or -1 if no data is available.

#### function flush()

<a id="ad7f9b8cf52f29a390fafc3003f1ecd99"></a>&#8203;

```cpp
void flush() override
```

#### function connected()

<a id="a5eb01b0909582692e00b07c41ec7bd22"></a>&#8203;

```cpp
uint8_t connected() override
```

- **Return**: True if the client is connected, false otherwise.

#### function operator bool()

<a id="a4674f613e683a4b56ff42ac673573089"></a>&#8203;

```cpp
 operator bool() override
```

### Extended Client API

These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

#### function remoteIP()

<a id="aad926ad92b0e7754620e9ab249ad73e8"></a>&#8203;

```cpp
String remoteIP()
```

- **Return**: The remote IP address as a String

#### function getMux()

<a id="a9dc458d3a5eced0cfecdbdc72e06d6c0"></a>&#8203;

```cpp
uint8_t getMux()
```

- **Return**: The socket position as a uint8_t

#### function getConnectionID()

<a id="a198f6e1698d43841c3a1ab287bca914d"></a>&#8203;

```cpp
uint8_t getConnectionID()
```

- **Return**: The internal connection number as a uint8_t

#### function beginWrite(uint16_t)

<a id="a3faf91fd6a17294a5915ce57ac5bdc0d"></a>&#8203;

```cpp
bool beginWrite(uint16_t size)
```

Use this to have the modem initiate a send data prompt which you can then fill using stream.write() commands. This is useful for sending large amounts of data in small chunks. It is analogous to the beginPublish() and endPublish() methods in PubSubClient.

- **Parameters**:
  - **size** The size of data to send. The maximum length varies by module
- **Return**: True if the module is ready to receive data to forward to the TCP connection.

#### function endWrite(uint16_t)

<a id="a36e18c3adb596ab7d299796e658f42a5"></a>&#8203;

```cpp
bool endWrite(uint16_t expected_size = 0)
```

- **Parameters**:
  - **expected_size** The size of data that should have been sent. If a non-zero value is given, the function will check that the module has sent the expected amount of data. Does not work on all modules.
- **Return**: True if the module has successfully sent the data to the TCP connection.

### Client SSL configuration functions

#### function setSSLContextIndex(uint8_t)

<a id="a2bc46f89e3e2e15ddaf137a760e51e61"></a>&#8203;

```cpp
virtual void setSSLContextIndex(uint8_t sslCtxIndex)
```

> [!IMPORTANT]
> The SSL context index set here must be **exactly what the modem will use as the context identifier within AT commands**. Use whatever indexing the modem uses. This library will **not** adjust or validate the index for you. If unspecified, this library will use [TINY_GSM_DEFAULT_SSL_CTX](../files/_tiny_gsm_s_s_l_8tpp.md#a10d35708942586581bbce94e1838039f).

<!-- end alert -->

> [!NOTE]
> This is not the same as the position of the client in the modem's socket array (the mux) or the connection identifier. The context index is a separate identifier used by the modem to manage groups of SSL settings.

<!-- end alert -->

- **Parameters**:
  - **sslCtxIndex** The SSL context index

#### function setSSLAuthMode(SSLAuthMode)

<a id="a4b46715fbe03e7814302861c720ab022"></a>&#8203;

```cpp
virtual void setSSLAuthMode(SSLAuthMode mode)
```

- **Parameters**:
  - **mode** The SSL authorization mode

#### function setSSLVersion(SSLVersion)

<a id="a90fa586822a2848ef1c0799b5f86a72d"></a>&#8203;

```cpp
virtual void setSSLVersion(SSLVersion version)
```

- **Parameters**:
  - **version** The SSL version

### Client PSK assignment functions

#### function setPSKTableName(const char \*)

<a id="a64c8288ba08845f36933f2b551346d59"></a>&#8203;

```cpp
virtual void setPSKTableName(const char * pskTableName)
```

- **Parameters**:
  - **pskTableName** The PSK table name

#### function setPSKTableName(const String &)

<a id="ada834301f0221d06538c70cbd84f378b"></a>&#8203;

```cpp
virtual void setPSKTableName(const String & pskTableName)
```

- **Parameters**:
  - **pskTableName** The PSK table name

#### function setPreSharedKey(const char \*, const char \*)

<a id="aed7d395100a2c79405bb1aa75fea7b14"></a>&#8203;

```cpp
virtual void setPreSharedKey(const char * pskIdent, const char * psKey)
```

- **Parameters**:
  - **pskIdent** The pre-shared key identity (also called the identity hint or just hint)
  - **psKey** The pre-shared key

#### function setPreSharedKey(const String &, const String &)

<a id="abba6fff24f0aa3d7e350a5d412c4906e"></a>&#8203;

```cpp
virtual void setPreSharedKey(const String & pskIdent, const String & psKey)
```

- **Parameters**:
  - **pskIdent** The pre-shared key identity (also called the identity hint or just hint)
  - **psKey** The pre-shared key

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
