---
title: TinyGsmXBee::GsmClientSecureXBee
---

# TinyGsmXBee::GsmClientSecureXBee (class)

**Module:** **[TinyGsmXBee](class_tiny_gsm_x_bee.html)** **/** **[GsmClientXBee](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.html)** **/** **[TinyGsmXBee::GsmClientSecureXBee](class_tiny_gsm_x_bee_1_1_gsm_client_secure_x_bee.html)** **/**

Inner secure client.

`#include <src/TinyGsmClientXBee.h>`

Inherits from TinyGsmXBee::GsmClientXBee, GsmSecureClient, 

## Extended Client API




These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

### Public Functions

|                | Name           |
| -------------- | -------------- |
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

## Client certificate assignment functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
| virtual  | **[setCACertName](class_gsm_secure_client.md#a6e4efbb501cc444aa5533ac83e818660)**( CAcertName = , ) <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setCACertName](class_gsm_secure_client.md#a9c531872f5eea9ebb7d7242480af40e8)**( CAcertName = , ) <br>Set the CA certificate name to use for this connection. |
| virtual  | **[setClientCertName](class_gsm_secure_client.md#ad748837d7cbd8094d19bf0db83d8c250)**( clientCertName = , ) <br>Set the client certificate name to use for this connection. |
| virtual  | **[setClientCertName](class_gsm_secure_client.md#a409325e292e26ca63477c9fb5a7012ce)**( clientCertName = , ) <br>Set the client certificate name to use for this connection. |
| virtual  | **[setPrivateKeyName](class_gsm_secure_client.md#a9c94b672781edf4f0ffbb474825ffa99)**( clientKeyName = , ) <br>Set the client private key name to use for this connection. |
| virtual  | **[setPrivateKeyName](class_gsm_secure_client.md#ad9aa73781d1ce7022242b4eda36a0c27)**( clientKeyName = , ) <br>Set the client private key name to use for this connection. |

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
| virtual  | **[connect](#a11b3b08eab473c8750c3128a5560391f)**( host = ,  port = ,  timeout_s = , ) override <br>Connect to a server using a host name and port number, with a specified timeout. |
|  | **[connect](#a40b4b293e14190d414fb3da6c74d2be7)**( host = ,  port = , ) override <br>Connect to a server using a host name and port number. |
|  | **[connect](#acd63798ba05b8603dc182e556ac071c4)**( ip = ,  port = ,  timeout_s = , ) override <br>Connect to a server using an IPAddress and port number, with a specified timeout. |
|  | **[connect](#a376bb50f8616e8ee60d8c95213c25c76)**( ip = ,  port = , ) override <br>Connect to a server using an IPAddress and port number. |
| virtual  | **[stop](#af5f978302d868851e321d0a1e1a1ac61)**( maxWaitMs = , ) override <br>Close the client connection, with a specified maximum wait time for the operation. |
| virtual  | **[init](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a0212186fe8e1e04c8fa4f81232ca591a)**( modem = ,   = 0, ) override <br>Initialize the TCP client with a modem. |
|  | **[write](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#ab51e800c7a1dfa177f1ae5d09adc63dc)**( buf = ,  size = , ) override <br>Writes data out on the client using the modem send functionality. |
|  | **[write](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a59bd6e6029ebe98006dd898a7c42c237)**( c = , ) override <br>Writes a single byte of data to the modem for sending. |
|  | **[available](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a21ee4acbd514b72b098aa4898cd47667)**() override <br>Get the number of bytes available for in the client&#x27;s receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip&#x27;s internal fifo (where supported). |
|  | **[read](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a41748f9870588b6456eff57d1f452c9d)**( buf = ,  size = , ) override <br>Read data from the client&#x27;s receive buffer into a user provided buffer. |
|  | **[read](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a761df3d45f302234917c02b3cb7ae544)**() override <br>Read a single byte from the client&#x27;s receive buffer. |
|  | **[peek](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a0952b90601b370f4563c084a0ead9660)**() override <br>Peek at the next byte in the client&#x27;s receive buffer without removing it. |
|  | **[flush](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a87793d47cabaaa0fc0b1ea377a559377)**() override <br>Flush the client&#x27;s send buffer (ie, wait for all data to be sent). |
|  | **[connected](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a292bf81509bec5a79245f29df758dd86)**() override <br>Check if the client is connected. |
|  | **[remoteIP](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a52bfe5db6336dc2c2a64ca9b50717168)**() <br>Get the remote IP address of the connected client. |

## Public Functions Documentation

### functionconnect
<a id="a11b3b08eab473c8750c3128a5560391f"></a>

```cpp
virtual  connect( host = ,  port = ,  timeout_s = , ) override
```





> [!TIP]
> Every time you call the [connect()](class_tiny_gsm_x_bee_1_1_gsm_client_secure_x_bee.md#a11b3b08eab473c8750c3128a5560391f) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.



> [!NOTE]
> The XBee saves all connection information (ssid/pwd etc) except IP address and port number, in flash (NVM). The NVM is be updated only when it is initialized. The TCP connection itself is not opened until you attempt to send data. Because all settings are saved to flash, it is possible (or likely) that you could send data even if you haven't "made" any connection.

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionconnect
<a id="a40b4b293e14190d414fb3da6c74d2be7"></a>

```cpp
 connect( host = ,  port = , ) override
```



- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionconnect
<a id="acd63798ba05b8603dc182e556ac071c4"></a>

```cpp
 connect( ip = ,  port = ,  timeout_s = , ) override
```


The default implementation of this function converts the IPAddress to a string and calls the [connect(const char* host, uint16_t port, int
timeout_s)](class_tiny_gsm_x_bee_1_1_gsm_client_secure_x_bee.md#a11b3b08eab473c8750c3128a5560391f) function.

- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionconnect
<a id="a376bb50f8616e8ee60d8c95213c25c76"></a>

```cpp
 connect( ip = ,  port = , ) override
```



- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionstop
<a id="af5f978302d868851e321d0a1e1a1ac61"></a>

```cpp
virtual  stop( maxWaitMs = , ) override
```


If there is modem remaining in the modem buffer before the connection is closed, it will be dumped and lost.



> [!NOTE]
> The max wait time is the time to give the modem to close the connection cleanly. If there is modem remaining in the modem buffer before the connection is closed, the total time before this function returns may be longer than the max wait time, as dumping the modem buffer may take additional time.


Because settings are saved in flash, the XBEE will attempt to reconnect to the previous socket if it receives any outgoing data. Setting sock_connected to false after the stop ensures that [connected()](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a292bf81509bec5a79245f29df758dd86) will return false after a stop has been ordered. This makes it play much more nicely with libraries like PubSubClient.

- **Parameters**:
  - **maxWaitMs** The maximum time to wait for the connection to close, in milliseconds.

### functioninit
<a id="a0212186fe8e1e04c8fa4f81232ca591a"></a>

```cpp
virtual  init( modem = ,   = 0, ) override
```





> [!NOTE]
> The XBee does not support multiplexing in transparent/command mode. The much more complicated API mode is needed for multiplexing.

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **** 
- **Return**: true if initialization was successful, false otherwise.

### functionwrite
<a id="ab51e800c7a1dfa177f1ae5d09adc63dc"></a>

```cpp
 write( buf = ,  size = , ) override
```



- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

### functionwrite
<a id="a59bd6e6029ebe98006dd898a7c42c237"></a>

```cpp
 write( c = , ) override
```





> [!WARNING]
> This function is not efficient for sending large amounts of data. Use the [write(const uint8_t* buf, size_t size)](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#ab51e800c7a1dfa177f1ae5d09adc63dc) or write(const
> char* str) function instead.

- **Parameters**:
  - **c** The byte of data to send
- **Return**: The number of bytes written

### functionavailable
<a id="a21ee4acbd514b72b098aa4898cd47667"></a>

```cpp
 available() override
```



- **Return**: The number of bytes available in the client&#x27;s receive buffer.

### functionread
<a id="a41748f9870588b6456eff57d1f452c9d"></a>

```cpp
 read( buf = ,  size = , ) override
```



- **Parameters**:
  - **buf** The buffer to read data into.
  - **size** The maximum number of bytes to read.
- **Return**: The number of bytes actually read.

### functionread
<a id="a761df3d45f302234917c02b3cb7ae544"></a>

```cpp
 read() override
```



- **Return**: The byte read, or -1 if no data is available.

### functionpeek
<a id="a0952b90601b370f4563c084a0ead9660"></a>

```cpp
 peek() override
```



- **Return**: The next byte, or -1 if no data is available.

### functionflush
<a id="a87793d47cabaaa0fc0b1ea377a559377"></a>

```cpp
 flush() override
```



### functionconnected
<a id="a292bf81509bec5a79245f29df758dd86"></a>

```cpp
 connected() override
```



- **Return**: True if the client is connected, false otherwise.

### functionremoteIP
<a id="a52bfe5db6336dc2c2a64ca9b50717168"></a>

```cpp
 remoteIP()
```




> [!NOTE]
> This function hides the non-virtual [remoteIP()](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a52bfe5db6336dc2c2a64ca9b50717168) function in the base class, which is not virtual.

- **Return**: The remote IP address as a String

## Public Functions Documentation

### Extended Client API




These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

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
