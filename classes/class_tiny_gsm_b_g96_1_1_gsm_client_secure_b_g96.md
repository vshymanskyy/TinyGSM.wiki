---
title: "TinyGsmBG96::GsmClientSecureBG96"
description: "Inner secure client."
id: "class_tiny_gsm_b_g96_1_1_gsm_client_secure_b_g96"
kind: "class"
project: "TinyGSM"
version: "0.12.0"
source_file: "src/TinyGsmClientBG96.h"
source_line: 231
generated_at: "2026-10-02"
---

# TinyGsmBG96::GsmClientSecureBG96 (class)

**Module:** **[TinyGsmBG96](class_tiny_gsm_b_g96.html)** **/** **[GsmClientBG96](class_tiny_gsm_b_g96_1_1_gsm_client_b_g96.html)** **/** **[TinyGsmBG96::GsmClientSecureBG96](class_tiny_gsm_b_g96_1_1_gsm_client_secure_b_g96.html)**
Inner secure client.

`#include <src/TinyGsmClientBG96.h>`

Inherits from TinyGsmBG96::GsmClientBG96, GsmSecureClient

## Arduino Client interface

| | Name |
| --- | --- |
| *virtual*<br>void | **[stop](class_gsm_client.md#a138ad35447383cc62d99c037743e4210)**(uint32_t maxWaitMs)<br>Close the client connection, with a specified maximum wait time for the operation. |
| *override*<br>size_t | **[write](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb)**(const uint8_t \* buf, size_t size)<br>Writes data out on the client using the modem send functionality. |
| *override*<br>int | **[peek](class_gsm_client.md#aa684170a2aa623822ccc3d428568913e)**()<br>Peek at the next byte in the client's receive buffer without removing it. |
| *override*<br>void | **[flush](class_gsm_client.md#ad7f9b8cf52f29a390fafc3003f1ecd99)**()<br>Flush the client's send buffer (ie, wait for all data to be sent). |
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

## Client certificate assignment functions

| | Name |
| --- | --- |
| *virtual*<br>void | **[setCACertName](class_gsm_secure_client.md#a6e4efbb501cc444aa5533ac83e818660)**(const char \* CAcertName)<br>Set the CA certificate name to use for this connection. |
| *virtual*<br>void | **[setCACertName](class_gsm_secure_client.md#a9c531872f5eea9ebb7d7242480af40e8)**(const String & CAcertName)<br>Set the CA certificate name to use for this connection. |
| *virtual*<br>void | **[setClientCertName](class_gsm_secure_client.md#ad748837d7cbd8094d19bf0db83d8c250)**(const char \* clientCertName)<br>Set the client certificate name to use for this connection. |
| *virtual*<br>void | **[setClientCertName](class_gsm_secure_client.md#a409325e292e26ca63477c9fb5a7012ce)**(const String & clientCertName)<br>Set the client certificate name to use for this connection. |
| *virtual*<br>void | **[setPrivateKeyName](class_gsm_secure_client.md#a9c94b672781edf4f0ffbb474825ffa99)**(const char \* clientKeyName)<br>Set the client private key name to use for this connection. |
| *virtual*<br>void | **[setPrivateKeyName](class_gsm_secure_client.md#ad9aa73781d1ce7022242b4eda36a0c27)**(const String & clientKeyName)<br>Set the client private key name to use for this connection. |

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
| *virtual*<br>*override*<br>int | **[connect](#ab1725ab7e9ea18c7108b2f5c1a6695df)**(const char \* host, uint16_t port, int timeout_s)<br>Connect to a server using a host name and port number, with a specified timeout. |
| *override*<br>int | **[available](#ab4cec47a16e502cb46dbae02d6c73ebe)**()<br>Get the number of bytes available for in the client's receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip's internal fifo (where supported). |
| *override*<br>int | **[read](#a13b2a6646ae719223bd7c7e2a3f58d97)**(uint8_t \* buf, size_t size)<br>Read data from the client's receive buffer into a user provided buffer. |
| *override*<br>int | **[read](#a854f707034afdd9e3be34817ee58dc48)**()<br>Read a single byte from the client's receive buffer. |
| *override*<br>uint8_t | **[connected](#a5fcf7001167fe48938bd9491577c4302)**()<br>Check if the client is connected. |
| *virtual*<br>*override*<br>bool | **[init](class_tiny_gsm_b_g96_1_1_gsm_client_b_g96.md#a18e26d6459c313864c86e6fe6915871f)**([TinyGsmBG96](class_tiny_gsm_b_g96.md) \* modem, uint8_t mux = 0)<br>Initialize the TCP client with a modem and optionally a multiplexing channel. |

## Public Functions Documentation

### function connect(const char \*, uint16_t, int)

<a id="ab1725ab7e9ea18c7108b2f5c1a6695df"></a>&#8203;

```cpp
virtual int connect(const char * host, uint16_t port, int timeout_s) override
```

> [!TIP]
> Every time you call the [connect()](class_tiny_gsm_b_g96_1_1_gsm_client_secure_b_g96.md#ab1725ab7e9ea18c7108b2f5c1a6695df) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.

<!-- end alert -->

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### function available()

<a id="ab4cec47a16e502cb46dbae02d6c73ebe"></a>&#8203;

```cpp
int available() override
```

- **Return**: The number of bytes available in the client&#x27;s receive buffer.

### function read(uint8_t \*, size_t)

<a id="a13b2a6646ae719223bd7c7e2a3f58d97"></a>&#8203;

```cpp
int read(uint8_t * buf, size_t size) override
```

- **Parameters**:
  - **buf** The buffer to read data into.
  - **size** The maximum number of bytes to read.
- **Return**: The number of bytes actually read.

### function read()

<a id="a854f707034afdd9e3be34817ee58dc48"></a>&#8203;

```cpp
int read() override
```

- **Return**: The byte read, or -1 if no data is available.

### function connected()

<a id="a5fcf7001167fe48938bd9491577c4302"></a>&#8203;

```cpp
uint8_t connected() override
```

- **Return**: True if the client is connected, false otherwise.

### function init(TinyGsmBG96 \*, uint8_t)

<a id="a18e26d6459c313864c86e6fe6915871f"></a>&#8203;

```cpp
virtual bool init(TinyGsmBG96 * modem, uint8_t mux = 0) override
```

> [!NOTE]
> The BG96 allows you choose the multiplexing channel number, but if the input mux channel number is already in use and other mux channels are available, this library will select the next available one. Use the [getMux()](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0) function to get the assigned multiplexing channel number after a successful connection.

<!-- end alert -->

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **mux** The **zero-indexed** position of this client in the corresponding modem&#x27;s socket array. This is identical to the identifier the modem uses internally to identify the socket for the BG96.
- **Return**: true if initialization was successful, false otherwise.

## Public Functions Documentation

### Arduino Client interface

#### function stop(uint32_t)

<a id="a138ad35447383cc62d99c037743e4210"></a>&#8203;

```cpp
virtual void stop(uint32_t maxWaitMs)
```

If there is modem remaining in the modem buffer before the connection is closed, it will be dumped and lost.

> [!NOTE]
> The max wait time is the time to give the modem to close the connection cleanly. If there is modem remaining in the modem buffer before the connection is closed, the total time before this function returns may be longer than the max wait time, as dumping the modem buffer may take additional time.

<!-- end alert -->

- **Parameters**:
  - **maxWaitMs** The maximum time to wait for the connection to close, in milliseconds.

#### function write(const uint8_t \*, size_t)

<a id="a528d5a4c7d75a6951ec236b7b46fcedb"></a>&#8203;

```cpp
size_t write(const uint8_t * buf, size_t size) override
```

- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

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

### Client certificate assignment functions

#### function setCACertName(const char \*)

<a id="a6e4efbb501cc444aa5533ac83e818660"></a>&#8203;

```cpp
virtual void setCACertName(const char * CAcertName)
```

- **Parameters**:
  - **CAcertName** The CA certificate name

#### function setCACertName(const String &)

<a id="a9c531872f5eea9ebb7d7242480af40e8"></a>&#8203;

```cpp
virtual void setCACertName(const String & CAcertName)
```

- **Parameters**:
  - **CAcertName** The CA certificate name

#### function setClientCertName(const char \*)

<a id="ad748837d7cbd8094d19bf0db83d8c250"></a>&#8203;

```cpp
virtual void setClientCertName(const char * clientCertName)
```

- **Parameters**:
  - **clientCertName** The client certificate name

#### function setClientCertName(const String &)

<a id="a409325e292e26ca63477c9fb5a7012ce"></a>&#8203;

```cpp
virtual void setClientCertName(const String & clientCertName)
```

- **Parameters**:
  - **clientCertName** The client certificate name

#### function setPrivateKeyName(const char \*)

<a id="a9c94b672781edf4f0ffbb474825ffa99"></a>&#8203;

```cpp
virtual void setPrivateKeyName(const char * clientKeyName)
```

- **Parameters**:
  - **clientKeyName** The client private key name

#### function setPrivateKeyName(const String &)

<a id="ad9aa73781d1ce7022242b4eda36a0c27"></a>&#8203;

```cpp
virtual void setPrivateKeyName(const String & clientKeyName)
```

- **Parameters**:
  - **clientKeyName** The client private key name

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
