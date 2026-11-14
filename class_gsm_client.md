<!--
---
title: "GsmClient"
description: "The TCP client class."
id: "class_gsm_client"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmTCP.tpp"
source_line: 826
generated_at: "2026-11-13"
---
-->

# GsmClient (class)

**Module:** **[GsmClient](class_gsm_client.html)**
The TCP client class.

> [!NOTE]
> This is a base class for TCP clients, but it is NOT an inner class of the [TinyGsmTCP](class_tiny_gsm_t_c_p.md) class.

<!-- end alert -->

**Todo**: [todo](todo.html#_todo000005)

`#include <src/mixins/TinyGsmTCP.tpp>`

## Client constructors and initialization

| | Name |
| --- | --- |
| | **[GsmClient](#aaac2caa051e733446db50d3edc9d351c)**()<br>Create a new TCP client. |
| | **[GsmClient](#ae9a7f8a471490153f35f2c71a8b32369)**(modemType & modem, uint8_t mux = 0)<br>Create a new TCP client and bind it to a modem and optionally a multiplexing channel. |
| *virtual*<br>bool | **[init](#ae3ee4c7ba5b0cb8cab75d17a35b1ddf9)**(modemType \* modem, uint8_t mux = 0, bool strictAttach = false)<br>Initialize this client with modem context and multiplexing channel. |
| bool | **[init](#a634cebf24566373e04d29f43009bd1f9)**(modemType & modem, uint8_t mux = 0, bool strictAttach = false)<br>Initialize this client with optional strict mux assignment. |

## Arduino Client interface

| | Name |
| --- | --- |
| *virtual*<br>int | **[connect](#ac3343dcdf3ba62f63aeb3b0775e4a93a)**(const char \* host, uint16_t port, int timeout_s) = 0<br>Connect to a server using a host name and port number, with a specified timeout. |
| *virtual*<br>int | **[connect](#aec4d4702d5652a7ccce867f0dcb1fd29)**(IPAddress ip, uint16_t port, int timeout_s)<br>Connect to a server using an IPAddress and port number, with a specified timeout. |
| *override*<br>int | **[connect](#a6e86eac67796044a92dba6695e2f6f9f)**(const char \* host, uint16_t port)<br>Connect to a server using a host name and port number. |
| *override*<br>int | **[connect](#a19fa0b322c6fb17a1d0de28d747222ec)**(IPAddress ip, uint16_t port)<br>Connect to a server using an IPAddress and port number. |
| *virtual*<br>void | **[stop](#a138ad35447383cc62d99c037743e4210)**(uint32_t maxWaitMs)<br>Close the client connection, with a specified maximum wait time for the operation. |
| *override*<br>void | **[stop](#acac60bc3c9cb1e7d58e2b13833e4c720)**()<br>Close the client connection, with a default maximum wait time. |
| *override*<br>size_t | **[write](#a528d5a4c7d75a6951ec236b7b46fcedb)**(const uint8_t \* buf, size_t size)<br>Writes data out on the client using the modem send functionality. |
| *override*<br>size_t | **[write](#a3afda0b395cdc163a542915c90c3647b)**(uint8_t c)<br>Writes a single byte of data to the modem for sending. |
| *override*<br>int | **[available](#a5327499ee49bd0f7ca6ea292de7fe492)**()<br>Get the number of bytes available for in the client's receive buffer. This returns the combined total of the number of bytes available in the TinyGSM fifo and the modem chip's internal fifo (where supported). |
| *override*<br>int | **[read](#a2cd9c417964981283684cdea7ac7d3c2)**(uint8_t \* buf, size_t size)<br>Read data from the client's receive buffer into a user provided buffer. |
| *override*<br>int | **[read](#af3b9f9b2908979e751098c222fc655d4)**()<br>Read a single byte from the client's receive buffer. |
| *override*<br>int | **[peek](#aa684170a2aa623822ccc3d428568913e)**()<br>Peek at the next byte in the client's receive buffer without removing it. |
| *override*<br>void | **[flush](#ad7f9b8cf52f29a390fafc3003f1ecd99)**()<br>Flush the client's send buffer (ie, wait for all data to be sent). |
| *override*<br>uint8_t | **[connected](#a5eb01b0909582692e00b07c41ec7bd22)**()<br>Check if the client is connected. |
| *override*<br> | **[operator bool](#a4674f613e683a4b56ff42ac673573089)**()<br>Check if the client is connected (overrides operator bool). |
| bool | **[isAttached](#a93f9f7b5506360d1acbf7fb7d319f75c)**()<br>Check whether this client is initialized with a modem. |
| bool | **[isSecure](#a23748684e4bb65413d4be04a17f15ec1)**()<br>Check whether this is a secure client. |
| void | **[detach](#acb2ed428effc66f54c68ec477aebe411)**()<br>Detach this client from its modem and release its socket slot. |
| *virtual*<br> | **[~GsmClient](#a7f3a7fe8dd9fd3d3abe41fa8e811bb50)**()<br>destructor - need to remove self from the socket pointer array |

## Extended Client API

These functions are **NOT** virtual to avoid linker errors if one or more of them are not implemented in a derived class. Derived classes that implement these functions can hide the base class versions to implement them.

| | Name |
| --- | --- |
| String | **[remoteIP](#aad926ad92b0e7754620e9ab249ad73e8)**()<br>Get the remote IP address of the connected client. |
| uint8_t | **[getMux](#a9dc458d3a5eced0cfecdbdc72e06d6c0)**()<br>Get the **zero-indexed** position of the client in the corresponding modem&#x27;s socket array. |
| uint8_t | **[getConnectionID](#a198f6e1698d43841c3a1ab287bca914d)**()<br>Get the number that the modem uses internally to identify the connection. In most cases, this is the same as the socket position. |
| bool | **[beginWrite](#a3faf91fd6a17294a5915ce57ac5bdc0d)**(uint16_t size)<br>Begin writing to the modem client. |
| bool | **[endWrite](#a36e18c3adb596ab7d299796e658f42a5)**(uint16_t expected_size = 0)<br>Conclude a write to the module. |

## Public Functions Documentation

### Client constructors and initialization

#### function GsmClient()

<a id="aaac2caa051e733446db50d3edc9d351c"></a>&#8203;

```cpp
 GsmClient()
```

> [!WARNING]
> You must call the [init()](class_gsm_client.md#ae3ee4c7ba5b0cb8cab75d17a35b1ddf9) method before attempting to use a client created with this constructor.

<!-- end alert -->

#### function GsmClient(modemType &, uint8_t)

<a id="ae9a7f8a471490153f35f2c71a8b32369"></a>&#8203;

```cpp
explicit  GsmClient(modemType & modem, uint8_t mux = 0)
```

- **Parameters**:
  - **modem** Modem instance used by this client.
  - **mux** The **zero-indexed** position of this client in the corresponding modem&#x27;s socket array. For most modules, this is identical to the identifier the modem uses internally to identify the socket, but some modules (e.g., Sequans Monarch) use a 1-indexed identifier for the socket, so the mux number is not necessarily the same as the modem&#x27;s internal socket identifier.

#### function init(modemType \*, uint8_t, bool)

<a id="ae3ee4c7ba5b0cb8cab75d17a35b1ddf9"></a>&#8203;

```cpp
virtual bool init(modemType * modem, uint8_t mux = 0, bool strictAttach = false)
```

The default implementation attaches the client without strict mux requirements. Derived classes may override this when they need module- specific attach behavior.

- **Parameters**:
  - **modem** Pointer to the modem instance.
  - **mux** The **zero-indexed** position of this client in the corresponding modem&#x27;s socket array. For most modules, this is identical to the identifier the modem uses internally to identify the socket, but some modules (e.g., Sequans Monarch) use a 1-indexed identifier for the socket, so the mux number is not necessarily the same as the modem&#x27;s internal socket identifier.
  - **strictAttach** If true, require the requested mux for static mux clients.
- **Return**: true if initialization completed.

#### function init(modemType &, uint8_t, bool)

<a id="a634cebf24566373e04d29f43009bd1f9"></a>&#8203;

```cpp
bool init(modemType & modem, uint8_t mux = 0, bool strictAttach = false)
```

This helper is supported only for static mux modems. Dynamic mux clients do not support strict assignment and strict requests will fail.

- **Parameters**:
  - **modem** Pointer to the modem instance.
  - **mux** The preferred zero-indexed socket position.
  - **strictAttach** If true, require the requested mux for static mux clients.
- **Return**: true if initialization completed; otherwise false.

### Arduino Client interface

#### function connect(const char \*, uint16_t, int)

<a id="ac3343dcdf3ba62f63aeb3b0775e4a93a"></a>&#8203;

```cpp
virtual int connect(const char * host, uint16_t port, int timeout_s) = 0
```

> [!TIP]
> Every time you call the [connect()](class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a) function, it will stop the socket if there was one and it was connected. It will also clear the receive buffer before connecting.

<!-- end alert -->

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

#### function connect(IPAddress, uint16_t, int)

<a id="aec4d4702d5652a7ccce867f0dcb1fd29"></a>&#8203;

```cpp
virtual int connect(IPAddress ip, uint16_t port, int timeout_s)
```

The default implementation of this function converts the IPAddress to a string and calls the [connect(const char* host, uint16_t port, int
timeout_s)](class_gsm_client.md#ac3343dcdf3ba62f63aeb3b0775e4a93a) function.

- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
  - **timeout_s** The timeout for the connection attempt, in seconds.
- **Return**: 1 if the connection was successful, 0 otherwise.

#### function connect(const char \*, uint16_t)

<a id="a6e86eac67796044a92dba6695e2f6f9f"></a>&#8203;

```cpp
int connect(const char * host, uint16_t port) override
```

- **Parameters**:
  - **host** The host name of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

#### function connect(IPAddress, uint16_t)

<a id="a19fa0b322c6fb17a1d0de28d747222ec"></a>&#8203;

```cpp
int connect(IPAddress ip, uint16_t port) override
```

- **Parameters**:
  - **ip** The IP address of the server to connect to.
  - **port** The port number to connect to on the server.
- **Return**: 1 if the connection was successful, 0 otherwise.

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

#### function stop()

<a id="acac60bc3c9cb1e7d58e2b13833e4c720"></a>&#8203;

```cpp
void stop() override
```

#### function write(const uint8_t \*, size_t)

<a id="a528d5a4c7d75a6951ec236b7b46fcedb"></a>&#8203;

```cpp
size_t write(const uint8_t * buf, size_t size) override
```

- **Parameters**:
  - **buf** The buffer of data to send
  - **size** The size of the buffer
- **Return**: The number of bytes written

#### function write(uint8_t)

<a id="a3afda0b395cdc163a542915c90c3647b"></a>&#8203;

```cpp
size_t write(uint8_t c) override
```

> [!WARNING]
> This function is not efficient for sending large amounts of data. Use the [write(const uint8_t* buf, size_t size)](class_gsm_client.md#a528d5a4c7d75a6951ec236b7b46fcedb) or write(const
> char* str) function instead.

<!-- end alert -->

- **Parameters**:
  - **c** The byte of data to send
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

#### function read()

<a id="af3b9f9b2908979e751098c222fc655d4"></a>&#8203;

```cpp
int read() override
```

- **Return**: The byte read, or -1 if no data is available.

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

#### function isAttached()

<a id="a93f9f7b5506360d1acbf7fb7d319f75c"></a>&#8203;

```cpp
bool isAttached()
```

Use this after construction when registration may fail because all modem socket slots are already occupied.

- **Return**: <code>true</code> when initialized; otherwise <code>false</code>.

#### function isSecure()

<a id="a23748684e4bb65413d4be04a17f15ec1"></a>&#8203;

```cpp
bool isSecure()
```

- **Return**: <code>true</code> for a secure client; otherwise <code>false</code>.

#### function detach()

<a id="acb2ed428effc66f54c68ec477aebe411"></a>&#8203;

```cpp
void detach()
```

This only releases the TinyGSM client registration. It does not close an active connection. Call [stop()](class_gsm_client.md#acac60bc3c9cb1e7d58e2b13833e4c720) before detaching a connected client.

#### function ~GsmClient()

<a id="a7f3a7fe8dd9fd3d3abe41fa8e811bb50"></a>&#8203;

```cpp
virtual  ~GsmClient()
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

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
