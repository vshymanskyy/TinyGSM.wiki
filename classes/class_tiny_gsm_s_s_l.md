---
title: TinyGsmSSL
---

# TinyGsmSSL (class)

**Module:** **[TinyGsmSSL](class_tiny_gsm_s_s_l.html)**

The CRTP parent class for Secure Socket Layer (SSL) functions.



**Todo**: [todo](todo.html#_todo000024)

`#include <src/TinyGsmSSL.tpp>`


## Secure socket layer (SSL) certificate management functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[TinyGsmSSL](#ae06a24650580950b89ea75fae1b69f69)**() <br>Create the SSL capability mixin. |
|  | **[TinyGsmSSL](#a24c5b913b5699149df4eecb09fce08e1)**(modemType & , uint8_t  = 0) <br>Create the SSL capability mixin. |
| bool | **[loadCertificate](#a37576ebb1da4957d50bfdb00d7bfb5d4)**(const char * certificateName, const char * cert, const uint16_t len) <br>Load a new certificate onto the module. |
| bool | **[loadCertificate](#a3ea18286294277366e2343218805d4a2)**(const String & certificateName, const String & cert, const uint16_t len) <br>Load a new certificate onto the module. |
| bool | **[deleteCertificate](#ae5c88e14a3e8705f6f3539b134158bb5)**(const char * filename) <br>Delete a certificate by name from the module&#x27;s filesystem. |
| bool | **[deleteCertificate](#a50207a925b9fa646d3f9a1656a62339c)**(const String & filename) <br>Delete a certificate by name from the module&#x27;s filesystem. |
| bool | **[printCertificate](#a3d084d7193a77544042f263ea44d0153)**(const char * filename, Stream & print_stream) <br>Print the contents of a certificate file to a stream. |
| bool | **[printCertificate](#a6f85e6dec386ba1c73184eeb2dee99b2)**(const String & filename, Stream & print_stream) <br>Print the contents of a certificate file to a stream. |
| bool | **[convertCertificate](#ac424ebd0ca5eec2fe28b0cc20063f059)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char * filename) <br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCertificate](#a3640a3173c6e6922da1158bfd5c64d87)**([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const String & filename) <br>Converts a certificate file into a format usable by the modem for SSL connections. |
| bool | **[convertCACertificate](#a29a6ab204f3b19dab26a859590808e8f)**(const char * ca_cert_name) <br>Convert a certificate authority (CA) certificate. |
| bool | **[convertCACertificate](#adb2c04b1aa22588531971b67806e5163)**(const String & ca_cert_name) <br>Convert a certificate authority (CA) certificate. |
| bool | **[convertClientCertificates](#ac88c474323560ed3772a6486dad3b2fa)**(const char * client_cert_name, const char * client_cert_key) <br>Convert a client certificate and its corresponding key. |
| bool | **[convertClientCertificates](#ab48d59377e67ea59e77a7bf342670853)**(const String & client_cert_name, const String & client_cert_key) <br>Convert a client certificate and its corresponding key. |
| bool | **[convertPSKandID](#a5feec123351eb37fcad6c69c872f4d8c)**(const char * psk, const char * pskIdent) <br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKandID](#a76d4c2acca371e82249f050c1b2c56a0)**(const String & psk, const String & pskIdent) <br>Convert a pre-shared key (PSK) and its corresponding identity. |
| bool | **[convertPSKTable](#afd308f593e5bea36e102f005e87971e5)**(const char * psk_table_name) <br>Convert a pre-shared key (PSK) table file. |
| bool | **[convertPSKTable](#a1ec5f5078e707d69c4c0db15a830c359)**(const String & psk_table_name) <br>Convert a pre-shared key (PSK) table file. |

## Public Functions Documentation

### Secure socket layer (SSL) certificate management functions



#### functionTinyGsmSSL
<a id="ae06a24650580950b89ea75fae1b69f69"></a>

```cpp
 TinyGsmSSL()

```



#### functionTinyGsmSSL
<a id="a24c5b913b5699149df4eecb09fce08e1"></a>

```cpp
explicit  TinyGsmSSL(modemType & , uint8_t  = 0)

```



#### functionloadCertificate
<a id="a37576ebb1da4957d50bfdb00d7bfb5d4"></a>

```cpp
bool loadCertificate(const char * certificateName, const char * cert, const uint16_t len)

```


Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### functionloadCertificate
<a id="a3ea18286294277366e2343218805d4a2"></a>

```cpp
bool loadCertificate(const String & certificateName, const String & cert, const uint16_t len)

```


Load a new certificate onto the module, including the whole text of the certificate. A file will be created (or updated) on the module's filesystem with the content of the certificate.

- **Parameters**:
  - **certificateName** The name of the certificate.
  - **cert** The certificate content.
  - **len** The length of the certificate content.
- **Return**: True if the certificate was successfully loaded, false otherwise.

#### functiondeleteCertificate
<a id="ae5c88e14a3e8705f6f3539b134158bb5"></a>

```cpp
bool deleteCertificate(const char * filename)

```


NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### functiondeleteCertificate
<a id="a50207a925b9fa646d3f9a1656a62339c"></a>

```cpp
bool deleteCertificate(const String & filename)

```


NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### functionprintCertificate
<a id="a3d084d7193a77544042f263ea44d0153"></a>

```cpp
bool printCertificate(const char * filename, Stream & print_stream)

```



> [!NOTE]
> For security reasons, this function may not be available for all modems.

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### functionprintCertificate
<a id="a6f85e6dec386ba1c73184eeb2dee99b2"></a>

```cpp
bool printCertificate(const String & filename, Stream & print_stream)

```



> [!NOTE]
> For security reasons, this function may not be available for all modems.

- **Parameters**:
  - **filename** The name of the certificate file.
  - **print_stream** The stream to print the certificate contents to.
- **Return**: True if the certificate was successfully printed, false otherwise.

#### functionconvertCertificate
<a id="ac424ebd0ca5eec2fe28b0cc20063f059"></a>

```cpp
bool convertCertificate([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const char * filename)

```


For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### functionconvertCertificate
<a id="a3640a3173c6e6922da1158bfd5c64d87"></a>

```cpp
bool convertCertificate([CertificateType](../files/_tiny_gsm_s_s_l_8tpp.md#a6e82b467d34d0e9d9706525ace1db58a) cert_type, const String & filename)

```


For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### functionconvertCACertificate
<a id="a29a6ab204f3b19dab26a859590808e8f"></a>

```cpp
bool convertCACertificate(const char * ca_cert_name)

```



- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### functionconvertCACertificate
<a id="adb2c04b1aa22588531971b67806e5163"></a>

```cpp
bool convertCACertificate(const String & ca_cert_name)

```



- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### functionconvertClientCertificates
<a id="ac88c474323560ed3772a6486dad3b2fa"></a>

```cpp
bool convertClientCertificates(const char * client_cert_name, const char * client_cert_key)

```


In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### functionconvertClientCertificates
<a id="ab48d59377e67ea59e77a7bf342670853"></a>

```cpp
bool convertClientCertificates(const String & client_cert_name, const String & client_cert_key)

```


In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### functionconvertPSKandID
<a id="a5feec123351eb37fcad6c69c872f4d8c"></a>

```cpp
bool convertPSKandID(const char * psk, const char * pskIdent)

```


In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### functionconvertPSKandID
<a id="a76d4c2acca371e82249f050c1b2c56a0"></a>

```cpp
bool convertPSKandID(const String & psk, const String & pskIdent)

```


In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### functionconvertPSKTable
<a id="afd308f593e5bea36e102f005e87971e5"></a>

```cpp
bool convertPSKTable(const char * psk_table_name)

```


In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

#### functionconvertPSKTable
<a id="a1ec5f5078e707d69c4c0db15a830c359"></a>

```cpp
bool convertPSKTable(const String & psk_table_name)

```


In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
