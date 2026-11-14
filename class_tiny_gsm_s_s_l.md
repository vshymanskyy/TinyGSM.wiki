<!--
---
title: "TinyGsmSSL"
description: "The CRTP parent class for Secure Socket Layer (SSL) functions."
id: "class_tiny_gsm_s_s_l"
kind: "class"
project: "TinyGSM"
version: "0.13.0-rc.1"
source_file: "src/mixins/TinyGsmSSL.tpp"
source_line: 192
generated_at: "2026-11-13"
---
-->

# TinyGsmSSL (class)

**Module:** **[TinyGsmSSL](class_tiny_gsm_s_s_l.html)**
The CRTP parent class for Secure Socket Layer (SSL) functions.

`#include <src/mixins/TinyGsmSSL.tpp>`

## Public Types

| | Name |
| --- | --- |
| typedef sslConfig | [SslConfig](#a60847b396f5d1cfa34c3d5bdf34ca9cc)<br>The SSL trait type used by this modem. |
| typedef [::GsmSecureContext](class_gsm_secure_context.md)< modemType, sslConfig > | [gsmSecureContext](#a5a7349e8ade6096a0d0ff0597ffd94e0)<br>The SSL context type used by this modem. |

## Secure socket layer (SSL) certificate management functions

| | Name |
| --- | --- |
| bool | **[loadCertificate](#afa8ff0e3881bb5b025cb6daf2b4efa02)**(const char \* certificateName, const char \* cert, const uint16_t len)<br>Load a new certificate onto the module. |
| bool | **[loadCertificate](#a69c6f8a4ae5996bb71a573ce7bfaf248)**(const String & certificateName, const String & cert, const uint16_t len)<br>Load a new certificate onto the module. |
| bool | **[deleteCertificate](#adff60b033191fedc513c3f6c7445cca8)**(const char \* filename)<br>Delete a certificate by name from the module's filesystem. |
| bool | **[deleteCertificate](#a9571f6df13910ee7cbb1ac60386e0213)**(const String & filename)<br>Delete a certificate by name from the module's filesystem. |
| bool | **[printCertificate](#aef557d4519efee86cc40853b0b81d2cf)**(const char \* filename, Stream & print_stream)<br>Print the contents of a certificate file to a stream. |
| bool | **[printCertificate](#a8794589c2c1adf521e482d717b30aef7)**(const String & filename, Stream & print_stream)<br>Print the contents of a certificate file to a stream. |
| bool | **[convertCertificate](#a22183a2218bb051e3ffe77956cbbdecd)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char \* filename)<br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCertificate](#a44bbe227785f617f7f20efe9666c90a4)**([CertificateType](_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const String & filename)<br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCACertificate](#a6aac45005be7a1ea6ea9c0bf724dce3d)**(const char \* ca_cert_name)<br>Convert a certificate authority (CA) certificate. |
| bool | **[convertCACertificate](#acc61495f2c9bbf2c454ffaea64943ea9)**(const String & ca_cert_name)<br>Convert a certificate authority (CA) certificate. |
| bool | **[convertClientCertificates](#a5e2b4dbc27be176787ec442cb83601a3)**(const char \* client_cert_name, const char \* client_cert_key)<br>Convert a client certificate and its corresponding key. |
| bool | **[convertClientCertificates](#a5db6567bd884fdfe42ec44c67977affc)**(const String & client_cert_name, const String & client_cert_key)<br>Convert a client certificate and its corresponding key. |
| bool | **[convertPSKandID](#a6593bdcff80e1032d216dadedc91adc8)**(const char \* psk, const char \* pskIdent)<br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKandID](#acf0c1c3ac1efb38316a51056d9e1225d)**(const String & psk, const String & pskIdent)<br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKTable](#aad1719af492eabcff57899371c56440b)**(const char \* psk_table_name)<br>Convert a pre-shared key (PSK) table file. |
| bool | **[convertPSKTable](#ac0330578643413a74bf22ba50f2dd504)**(const String & psk_table_name)<br>Convert a pre-shared key (PSK) table file. |
| uint8_t | **[findFirstUnassignedSSLContext](#a1923d6ca2e9f0a3ee434a1b8d19fe97d)**(uint8_t availableContextCount = SslConfig::kContextCount)<br>Find the first unassigned SSL context slot. |

## Public Types Documentation

### typedef SslConfig

<a id="a60847b396f5d1cfa34c3d5bdf34ca9cc"></a>&#8203;

```cpp
;
```

### typedef gsmSecureContext

<a id="a5a7349e8ade6096a0d0ff0597ffd94e0"></a>&#8203;

```cpp
;
```

## Public Functions Documentation

### Secure socket layer (SSL) certificate management functions

#### function loadCertificate(const char \*, const char \*, const uint16_t)

<a id="afa8ff0e3881bb5b025cb6daf2b4efa02"></a>&#8203;

```cpp
bool loadCertificate(const char * certificateName, const char * cert, const uint16_t len)
```

Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### function loadCertificate(const String &, const String &, const uint16_t)

<a id="a69c6f8a4ae5996bb71a573ce7bfaf248"></a>&#8203;

```cpp
bool loadCertificate(const String & certificateName, const String & cert, const uint16_t len)
```

Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### function deleteCertificate(const char \*)

<a id="adff60b033191fedc513c3f6c7445cca8"></a>&#8203;

```cpp
bool deleteCertificate(const char * filename)
```

NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### function deleteCertificate(const String &)

<a id="a9571f6df13910ee7cbb1ac60386e0213"></a>&#8203;

```cpp
bool deleteCertificate(const String & filename)
```

NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### function printCertificate(const char \*, Stream &)

<a id="aef557d4519efee86cc40853b0b81d2cf"></a>&#8203;

```cpp
bool printCertificate(const char * filename, Stream & print_stream)
```

> [!NOTE]
> For security reasons, this function may not be available for all modems.

<!-- end alert -->

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### function printCertificate(const String &, Stream &)

<a id="a8794589c2c1adf521e482d717b30aef7"></a>&#8203;

```cpp
bool printCertificate(const String & filename, Stream & print_stream)
```

> [!NOTE]
> For security reasons, this function may not be available for all modems.

<!-- end alert -->

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### function convertCertificate(CertificateType, const char \*)

<a id="a22183a2218bb051e3ffe77956cbbdecd"></a>&#8203;

```cpp
bool convertCertificate(CertificateType cert_type, const char * filename)
```

For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### function convertCertificate(CertificateType, const String &)

<a id="a44bbe227785f617f7f20efe9666c90a4"></a>&#8203;

```cpp
bool convertCertificate(CertificateType cert_type, const String & filename)
```

For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### function convertCACertificate(const char \*)

<a id="a6aac45005be7a1ea6ea9c0bf724dce3d"></a>&#8203;

```cpp
bool convertCACertificate(const char * ca_cert_name)
```

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### function convertCACertificate(const String &)

<a id="acc61495f2c9bbf2c454ffaea64943ea9"></a>&#8203;

```cpp
bool convertCACertificate(const String & ca_cert_name)
```

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### function convertClientCertificates(const char \*, const char \*)

<a id="a5e2b4dbc27be176787ec442cb83601a3"></a>&#8203;

```cpp
bool convertClientCertificates(const char * client_cert_name, const char * client_cert_key)
```

In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### function convertClientCertificates(const String &, const String &)

<a id="a5db6567bd884fdfe42ec44c67977affc"></a>&#8203;

```cpp
bool convertClientCertificates(const String & client_cert_name, const String & client_cert_key)
```

In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

> [!NOTE]
> On modems that do not require certificate conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### function convertPSKandID(const char \*, const char \*)

<a id="a6593bdcff80e1032d216dadedc91adc8"></a>&#8203;

```cpp
bool convertPSKandID(const char * psk, const char * pskIdent)
```

In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

> [!NOTE]
> On modems that do not require key conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### function convertPSKandID(const String &, const String &)

<a id="acf0c1c3ac1efb38316a51056d9e1225d"></a>&#8203;

```cpp
bool convertPSKandID(const String & psk, const String & pskIdent)
```

In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

> [!NOTE]
> On modems that do not require key conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### function convertPSKTable(const char \*)

<a id="aad1719af492eabcff57899371c56440b"></a>&#8203;

```cpp
bool convertPSKTable(const char * psk_table_name)
```

In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

> [!NOTE]
> On modems that do not require PSK table conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

#### function convertPSKTable(const String &)

<a id="ac0330578643413a74bf22ba50f2dd504"></a>&#8203;

```cpp
bool convertPSKTable(const String & psk_table_name)
```

In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

> [!NOTE]
> On modems that do not require PSK table conversion, this function simply returns true.

<!-- end alert -->

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

#### function findFirstUnassignedSSLContext(uint8_t)

<a id="a1923d6ca2e9f0a3ee434a1b8d19fe97d"></a>&#8203;

```cpp
uint8_t findFirstUnassignedSSLContext(uint8_t availableContextCount = SslConfig::kContextCount)
```

- **Parameters**:
  - **availableContextCount** The number of context slots to scan.
- **Return**: The first available slot index, or uint8_t(-1) if none are free.

---

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
