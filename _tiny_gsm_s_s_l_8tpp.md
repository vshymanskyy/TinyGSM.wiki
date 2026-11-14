<!--
---
title: "TinyGsmSSL.tpp"
description: "TLS/SSL connection helper mixin for secure clients."
id: "_tiny_gsm_s_s_l_8tpp"
kind: "file"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmSSL.tpp"
generated_at: "2026-11-13"
---
-->

# TinyGsmSSL.tpp (file)

**Module:** **[src](dir_68267d1309a1af8e8297ef4c3efbcdba.html)** **/** **[mixins](dir_e05fbe12678fd277ef09f25a0f358606.html)** **/** **[TinyGsmSSL.tpp](_tiny_gsm_s_s_l_8tpp.html)**
TLS/SSL connection helper mixin for secure clients.

**Author**
Volodymyr Shymanskyy

**License**
LGPL-3.0

**Copyright**
Copyright (c) 2016 Volodymyr Shymanskyy

**Date**
Nov 2016

## Classes

| | Name |
| --- | --- |
| struct | **TinyGsmSslConfigPreset** |
| class | **TinyGsmSSL** |
| class | **GsmSecureContext** |
| class | **GsmClientSecure** |

## Types

| | Name |
| --- | --- |
| enum class int8_t | [CertificateType](#a6e82b467d34d0e9d9706525ace1db58a) { CA_CERTIFICATE = 0, CLIENT_CERTIFICATE = 1, CLIENT_KEY = 2, CLIENT_PSK = 3, CLIENT_PSK_IDENTITY = 4, UNKNOWN = -1 }<br>Enum for different types of SSL/TLS certificates. |
| enum class int8_t | [SSLAuthMode](#ae4aaaef78c1c56ea03b96c5d9fbc7de6) { NO_VALIDATION = 0, CLIENT_VALIDATION = 1, CA_VALIDATION = 2, MUTUAL_AUTHENTICATION = 3, PRE_SHARED_KEYS = 4 }<br>Enum for different SSL/TLS authentication modes (auth_mode). |
| enum class int8_t | [SSLVersion](#a4cec5319261492fb0afbc8c3aded7055) { NO_SSL = -1, SSL3_0 = 0, TLS1_0 = 1, TLS1_1 = 2, TLS1_2 = 3, ALL_SSL = 4, TLS1_3 = 5 }<br>Enum for different SSL/TLS versions. |

## Defines

| | Name |
| --- | --- |
| | **[TINY_GSM_MODEM_CAN_SPECIFY_CERTS](#ad3d91380e642a96af1f95a4580f4abbd)**<br>flag to indicate that the modem can specify certificates for SSL connections |
| | **[TINY_GSM_MODEM_CAN_LOAD_CERTS](#aac0fce881342482cf800e2f6a5bef80f)**<br>flag to indicate that the modem can load certificates for SSL connections |
| | **[TINY_GSM_CERT_NAME_LENGTH](#a41943b3703fca063cbe79f5b66b0e6b0)**<br>The maximum length of a certificate file name - 32 characters plus a null terminator. |
| | **[TINY_GSM_PSK_IDENTITY_LENGTH](#a2d5fd77c95a0d2bef09d07517a9be413)**<br>The maximum length of the pre-shared key (PSK) identity (identifier/hint) - 32 characters plus a null terminator. |
| | **[TINY_GSM_PSK_LENGTH](#ae6d84603af7b7b9268401e39e28c2f8d)**<br>The maximum length of the pre-shared key (PSK) - 32 characters plus a null terminator. |
| | **[TINY_GSM_DEFAULT_SSL_CTX](#a10d35708942586581bbce94e1838039f)**<br>The default SSL context to use for SSL connections. |

### CertificateType

<a id="a6e82b467d34d0e9d9706525ace1db58a"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="a6e82b467d34d0e9d9706525ace1db58aaecddc45e2a6e1106d6f61124e8341fe0"></a>&#8203;CA_CERTIFICATE | 0 | The CA certificate is used to verify the server's certificate. This is the most common type of certificate used in SSL connections. |
| <a id="a6e82b467d34d0e9d9706525ace1db58aaecc3c839054eb1d1a57790adb495b837"></a>&#8203;CLIENT_CERTIFICATE | 1 | The client certificate is used to authenticate the client to the server. This is less common and is typically used in mutual authentication scenarios. |
| <a id="a6e82b467d34d0e9d9706525ace1db58aabdcc7bffd6e35f0d1947a40a00406d1d"></a>&#8203;CLIENT_KEY | 2 | The client key is used in conjunction with the client certificate for mutual authentication. It is a private key that should be kept secure and not shared. |
| <a id="a6e82b467d34d0e9d9706525ace1db58aa7e8677394b11273dc1179d36273ad0d1"></a>&#8203;CLIENT_PSK | 3 | The client pre-shared key is used for authentication in TLS-PSK connections. It is a secret key shared between the client and the server. |
| <a id="a6e82b467d34d0e9d9706525ace1db58aa64e57d56fa0a662c37be3c584c60088d"></a>&#8203;CLIENT_PSK_IDENTITY | 4 | The client pre-shared key identity is used in conjunction with the client PSK for authentication in TLS-PSK connections. |
| <a id="a6e82b467d34d0e9d9706525ace1db58aa696b031073e74bf2cb98e5ef201d4aa3"></a>&#8203;UNKNOWN | -1 | The UNKNOWN type is used to indicate that the certificate type is not recognized or is not specified. It is a placeholder for error handling or default cases. |

### SSLAuthMode

<a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6a5bbe11d023bdb24187171dbbbe598996"></a>&#8203;NO_VALIDATION | 0 | 0: no validation<br>- SRGD Note: Very insecure! You do not need to load any certificates onto your device for this. Not all servers will accept it. |
| <a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6a8466c823b4db581e9ec258cbc89438b3"></a>&#8203;CLIENT_VALIDATION | 1 | 1: the client provides the client certificate for the server to verify.<br>- SRGD Note: I do not believe this is commonly used. To use this, you must load a client certificate and a client key onto your device. |
| <a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6a7c299075479eabcf708ca6e900815ab8"></a>&#8203;CA_VALIDATION | 2 | 2: the client loads CA certificate to verify the server’s certificate.<br>- SRGD Note: This is a common authentication type used by browsers, where the browser verifies the server's certificate. For this to work, you must load either the server's intermediate or parent CA certificate onto your device. |
| <a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6a063f8cca243ce53bc75a23f55e5f4f31"></a>&#8203;MUTUAL_AUTHENTICATION | 3 | 3: mutual authentication.<br>- SRGD Note: This is used by AWS IoT Core and other IoT services. In this case you must load 3 certs to your device: The server's CA cert, the client cert, and the client key. |
| <a id="ae4aaaef78c1c56ea03b96c5d9fbc7de6ae2b26e2b86a2fe421288e787e3a34747"></a>&#8203;PRE_SHARED_KEYS | 4 | 4: pre-shared key encryption |

### SSLVersion

<a id="a4cec5319261492fb0afbc8c3aded7055"></a>&#8203;

| Enumerator | Value | Description |
| --- | --- | --- |
| <a id="a4cec5319261492fb0afbc8c3aded7055aea9405ac3051aa44373d965c82c1baa8"></a>&#8203;NO_SSL | -1 | No SSL/TLS, plain TCP connection. |
| <a id="a4cec5319261492fb0afbc8c3aded7055a9ad09b48b521a5e18ab2ffca4ed84442"></a>&#8203;SSL3_0 | 0 | SSL 3.0. |
| <a id="a4cec5319261492fb0afbc8c3aded7055a9bc53a2dac704e453a47fbcc3fd299cc"></a>&#8203;TLS1_0 | 1 | TLS 1.0. |
| <a id="a4cec5319261492fb0afbc8c3aded7055a49143cc84690af3e966affadd3b5eedd"></a>&#8203;TLS1_1 | 2 | TLS 1.1. |
| <a id="a4cec5319261492fb0afbc8c3aded7055a856386e3fab2cb40740622b380459862"></a>&#8203;TLS1_2 | 3 | TLS 1.2. |
| <a id="a4cec5319261492fb0afbc8c3aded7055a3034bc13fc6f991999ed934846eec63f"></a>&#8203;ALL_SSL | 4 | Try all SSL/TLS versions, the modem will negotiate the best version. |
| <a id="a4cec5319261492fb0afbc8c3aded7055aba96e49062069c22e4f69b1b68098c22"></a>&#8203;TLS1_3 | 5 | TLS 1.3. |

## Macros Documentation

### TINY_GSM_MODEM_CAN_SPECIFY_CERTS

<a id="ad3d91380e642a96af1f95a4580f4abbd"></a>&#8203;

```cpp
#define TINY_GSM_MODEM_CAN_SPECIFY_CERTS
```

### TINY_GSM_MODEM_CAN_LOAD_CERTS

<a id="aac0fce881342482cf800e2f6a5bef80f"></a>&#8203;

```cpp
#define TINY_GSM_MODEM_CAN_LOAD_CERTS
```

### TINY_GSM_CERT_NAME_LENGTH

<a id="a41943b3703fca063cbe79f5b66b0e6b0"></a>&#8203;

```cpp
#define TINY_GSM_CERT_NAME_LENGTH 33
```

This is the maximum length of a certificate file name used to refer to the certificate in the modems flash memory, not the certificate itself. The file name length limit varies by modem; some list a limit of 64 characters others don't list one. Increase this value if you want to use longer file names.

### TINY_GSM_PSK_IDENTITY_LENGTH

<a id="a2d5fd77c95a0d2bef09d07517a9be413"></a>&#8203;

```cpp
#define TINY_GSM_PSK_IDENTITY_LENGTH 33
```

This is the maximum length of the identity value itself, not a reference or file name. There is not a standard for the maximum length of a PSK identity, but 32 characters is a common limit. The null terminator is added to the end of the string to indicate the end of the string. Increase this value if you need a longer hint value

### TINY_GSM_PSK_LENGTH

<a id="ae6d84603af7b7b9268401e39e28c2f8d"></a>&#8203;

```cpp
#define TINY_GSM_PSK_LENGTH 33
```

This is the maximum length of the key itself, not a reference or file name. 32 characters is a common limit for the length of a PSK, though 64-255 characters can be used in IPsec PSK (Palo Alto). Increase this value if you need to use a longer key.

### TINY_GSM_DEFAULT_SSL_CTX

<a id="a10d35708942586581bbce94e1838039f"></a>&#8203;

```cpp
#define TINY_GSM_DEFAULT_SSL_CTX 0
```

This applies to **all** modems using the [GsmClientSecure](class_gsm_client_secure.md) class. The SSL context is a collection of SSL settings, not the connection identifier. This library uses SSL context 0 by default. At this time, all modems that support SSL via contexts show using context 0 in their documentation. If you find a modem that uses a different context, please let us know and we will add it to the list of modems that use a different default context.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
