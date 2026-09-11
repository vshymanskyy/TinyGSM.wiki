---
title: TinyGsmXBee::GsmClientXBee
---

# TinyGsmXBee::GsmClientXBee (class)

**Module:** **[TinyGsmXBee](class_tiny_gsm_x_bee.html)** **/** **[GsmClientXBee](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.html)**

Inner client.

`#include <src/TinyGsmClientXBee.h>`

Inherits from GsmClient&lt;TinyGsmXBee, TinyGsmXBeeTcpConfig&gt;
Inherited by TinyGsmXBee::GsmClientSecureXBee

## Extended Client API




These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

### Public Functions

|                | Name           |
| -------------- | -------------- |
| uint8_t | **[getMux](class_gsm_client.md#a9dc458d3a5eced0cfecdbdc72e06d6c0)**() <br>Get the <strong>zero-indexed</strong> position of the client in the corresponding modem&#x27;s socket array. |
| uint8_t | **[getConnectionID](class_gsm_client.md#a198f6e1698d43841c3a1ab287bca914d)**() <br>Get the number that the modem uses internally to identify the connection. In most cases, this is the same as the socket position. |
| bool | **[beginWrite](class_gsm_client.md#a3faf91fd6a17294a5915ce57ac5bdc0d)**(uint16_t size) <br>Begin writing to the modem client. |
| bool | **[endWrite](class_gsm_client.md#a36e18c3adb596ab7d299796e658f42a5)**(uint16_t expected_size = 0) <br>Conclude a write to the module. |

## Public Functions

|                | Name           |
| -------------- | -------------- |
| *virtual*<br>*override*<br>bool | **[init](#a0212186fe8e1e04c8fa4f81232ca591a)**([TinyGsmXBee](class_tiny_gsm_x_bee.md) * modem, uint8_t  = 0) <br>Initialize the TCP client with a modem. |
| *virtual*<br>*override*<br>int | **[connect](#a11b3b08eab473c8750c3128a5560391f)**(const char * host, uint16_t port, int timeout_s) <br>Connect to a server using a host name and port number, with a specified timeout. |
| *override*<br>int | **[connect](#a40b4b293e14190d414fb3da6c74d2be7)**(const char * host, uint16_t port) <br>Connect to a server using a host name and port number. |
| *override*<br>int | **[connect](#acd63798ba05b8603dc182e556ac071c4)**(IPAddress ip, uint16_t port, int timeout_s) <br>Connect to a server using an IPAddress and port number, with a specified timeout. |
| *override*<br>int | **[connect](#a376bb50f8616e8ee60d8c95213c25c76)**(IPAddress ip, uint16_t port) <br>Connect to a server using an IPAddress and port number. |
| *virtual*<br>*override*<br>void | **[stop](#af5f978302d868851e321d0a1e1a1ac61)**(uint32_t maxWaitMs) <br>Close the client connection, with a specified maximum wait time for the operation. |
| *override*<br>size_t | **[write](#ab51e800c7a1dfa177f1ae5d09adc63dc)**(const uint8_t * buf, size_t size) <br>Writes data out on the client using the modem send functionality. |
| *override*<br>size_t | **[write](#a59bd6e6029ebe98006dd898a7c42c237)**(uint8_t c) <br>Writes a single byte of data to the modem for sending. |
| *override*<br>int | **[available](#a21ee4acbd514b72b098aa4898cd47667)**() <br>Get the number of bytes available for in the client&#x27;s receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip&#x27;s internal fifo (where supported). |
| *override*<br>int | **[read](#a41748f9870588b6456eff57d1f452c9d)**(uint8_t * buf, size_t size) <br>Read data from the client&#x27;s receive buffer into a user provided buffer. |
| *override*<br>int | **[read](#a761df3d45f302234917c02b3cb7ae544)**() <br>Read a single byte from the client&#x27;s receive buffer. |
| *override*<br>int | **[peek](#a0952b90601b370f4563c084a0ead9660)**() <br>Peek at the next byte in the client&#x27;s receive buffer without removing it. |
| *override*<br>void | **[flush](#a87793d47cabaaa0fc0b1ea377a559377)**() <br>Flush the client&#x27;s send buffer (ie, wait for all data to be sent). |
| *override*<br>uint8_t | **[connected](#a292bf81509bec5a79245f29df758dd86)**() <br>Check if the client is connected. |
| String | **[remoteIP](#a52bfe5db6336dc2c2a64ca9b50717168)**() <br>Get the remote IP address of the connected client. |

## Public Functions Documentation

### functioninit
<a id="a0212186fe8e1e04c8fa4f81232ca591a"></a>

```cpp
virtual bool init([TinyGsmXBee](class_tiny_gsm_x_bee.md) * modem, uint8_t  = 0) override

```





> [!NOTE]
> The XBee does not support multiplexing in transparent/command mode. The much more complicated API mode is needed for multiplexing.

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **** 
- **Return**: true if initialization was successful, false otherwise.

### functionconnect
<a id="a11b3b08eab473c8750c3128a5560391f"></a>

```cpp
virtual int connect(const char * host, uint16_t port, int timeout_s) override

```





> [!TIP]
> Every time you call the [connect()](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a11b3b08eab473c8750c3128a5560391f) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.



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
int connect(const char * host, uint16_t port) override

```



- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionconnect
<a id="acd63798ba05b8603dc182e556ac071c4"></a>

```cpp
int connect(IPAddress ip, uint16_t port, int timeout_s) override

```


The default implementation of this function converts the IPAddress to a string and calls the [connect(const char* host, uint16_t port, int
timeout_s)](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a11b3b08eab473c8750c3128a5560391f) function.

- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionconnect
<a id="a376bb50f8616e8ee60d8c95213c25c76"></a>

```cpp
int connect(IPAddress ip, uint16_t port) override

```



- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

### functionstop
<a id="af5f978302d868851e321d0a1e1a1ac61"></a>

```cpp
virtual void stop(uint32_t maxWaitMs) override

```


If there is modem remaining in the modem buffer before the connection is closed, it will be dumped and lost.



> [!NOTE]
> The max wait time is the time to give the modem to close the connection cleanly. If there is modem remaining in the modem buffer before the connection is closed, the total time before this function returns may be longer than the max wait time, as dumping the modem buffer may take additional time.


Because settings are saved in flash, the XBEE will attempt to reconnect to the previous socket if it receives any outgoing data. Setting sock_connected to false after the stop ensures that [connected()](class_tiny_gsm_x_bee_1_1_gsm_client_x_bee.md#a292bf81509bec5a79245f29df758dd86) will return false after a stop has been ordered. This makes it play much more nicely with libraries like PubSubClient.

- **Parameters**:
  - **maxWaitMs** The maximum time to wait for the connection to close, in milliseconds.

### functionwrite
<a id="ab51e800c7a1dfa177f1ae5d09adc63dc"></a>

```cpp
size_t write(const uint8_t * buf, size_t size) override

```



- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

### functionwrite
<a id="a59bd6e6029ebe98006dd898a7c42c237"></a>

```cpp
size_t write(uint8_t c) override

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
int available() override

```



- **Return**: The number of bytes available in the client&#x27;s receive buffer.

### functionread
<a id="a41748f9870588b6456eff57d1f452c9d"></a>

```cpp
int read(uint8_t * buf, size_t size) override

```



- **Parameters**:
  - **buf** The buffer to read data into.
  - **size** The maximum number of bytes to read.
- **Return**: The number of bytes actually read.

### functionread
<a id="a761df3d45f302234917c02b3cb7ae544"></a>

```cpp
int read() override

```



- **Return**: The byte read, or -1 if no data is available.

### functionpeek
<a id="a0952b90601b370f4563c084a0ead9660"></a>

```cpp
int peek() override

```



- **Return**: The next byte, or -1 if no data is available.

### functionflush
<a id="a87793d47cabaaa0fc0b1ea377a559377"></a>

```cpp
void flush() override

```



### functionconnected
<a id="a292bf81509bec5a79245f29df758dd86"></a>

```cpp
uint8_t connected() override

```



- **Return**: True if the client is connected, false otherwise.

### functionremoteIP
<a id="a52bfe5db6336dc2c2a64ca9b50717168"></a>

```cpp
String remoteIP()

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
uint8_t getMux()

```



- **Return**: The socket position as a uint8_t

#### functiongetConnectionID
<a id="a198f6e1698d43841c3a1ab287bca914d"></a>

```cpp
uint8_t getConnectionID()

```



- **Return**: The internal connection number as a uint8_t

#### functionbeginWrite
<a id="a3faf91fd6a17294a5915ce57ac5bdc0d"></a>

```cpp
bool beginWrite(uint16_t size)

```


Use this to have the modem initiate a send data prompt which you can then fill using stream.write() commands. This is useful for sending large amounts of data in small chunks. It is analogous to the beginPublish() and endPublish() methods in PubSubClient.

- **Parameters**:
  - **size** The size of data to send. The maximum length varies by module
- **Return**: True if the module is ready to receive data to forward to the TCP connection.

#### functionendWrite
<a id="a36e18c3adb596ab7d299796e658f42a5"></a>

```cpp
bool endWrite(uint16_t expected_size = 0)

```



- **Parameters**:
  - **expected_size** The size of data that should have been sent. If a non-zero value is given, the function will check that the module has sent the expected amount of data. Does not work on all modules.
- **Return**: True if the module has successfully sent the data to the TCP connection.

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
