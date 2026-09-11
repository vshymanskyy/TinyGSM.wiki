---
title: TinyGsmSSL
---

# TinyGsmSSL (class)

**Module:** **[TinyGsmSSL](class_tiny_gsm_s_s_l.html)** **/**

The CRTP parent class for Secure Socket Layer (SSL) functions.



**Todo**: [todo](todo.html#_todo000024)

`#include <src/TinyGsmSSL.tpp>`


## Secure socket layer (SSL) certificate management functions



### Public Functions

|                | Name           |
| -------------- | -------------- |
|  | **[TinyGsmSSL](#ae06a24650580950b89ea75fae1b69f69)**() <br>Create the SSL capability mixin. |
|  | **[TinyGsmSSL](#a24c5b913b5699149df4eecb09fce08e1)**(  = ,   = 0, ) <br>Create the SSL capability mixin. |
|  | **[loadCertificate](#a37576ebb1da4957d50bfdb00d7bfb5d4)**( certificateName = ,  cert = ,  len = , ) <br>Load a new certificate onto the module. |
|  | **[loadCertificate](#a3ea18286294277366e2343218805d4a2)**( certificateName = ,  cert = ,  len = , ) <br>Load a new certificate onto the module. |
|  | **[deleteCertificate](#ae5c88e14a3e8705f6f3539b134158bb5)**( filename = , ) <br>Delete a certificate by name from the module&#x27;s filesystem. |
|  | **[deleteCertificate](#a50207a925b9fa646d3f9a1656a62339c)**( filename = , ) <br>Delete a certificate by name from the module&#x27;s filesystem. |
|  | **[printCertificate](#a3d084d7193a77544042f263ea44d0153)**( filename = ,  print_stream = , ) <br>Print the contents of a certificate file to a stream. |
|  | **[printCertificate](#a6f85e6dec386ba1c73184eeb2dee99b2)**( filename = ,  print_stream = , ) <br>Print the contents of a certificate file to a stream. |
|  | **[convertCertificate](#ac424ebd0ca5eec2fe28b0cc20063f059)**( cert_type = ,  filename = , ) <br>Converts a certificate file into a format usable by the modem for SSL connections. |
|  | **[convertCertificate](#a3640a3173c6e6922da1158bfd5c64d87)**( cert_type = ,  filename = , ) <br>Converts a certificate file into a format usable by the modem for SSL connections. |
|  | **[convertCACertificate](#a29a6ab204f3b19dab26a859590808e8f)**( ca_cert_name = , ) <br>Convert a certificate authority (CA) certificate. |
|  | **[convertCACertificate](#adb2c04b1aa22588531971b67806e5163)**( ca_cert_name = , ) <br>Convert a certificate authority (CA) certificate. |
|  | **[convertClientCertificates](#ac88c474323560ed3772a6486dad3b2fa)**( client_cert_name = ,  client_cert_key = , ) <br>Convert a client certificate and its corresponding key. |
|  | **[convertClientCertificates](#ab48d59377e67ea59e77a7bf342670853)**( client_cert_name = ,  client_cert_key = , ) <br>Convert a client certificate and its corresponding key. |
|  | **[convertPSKandID](#a5feec123351eb37fcad6c69c872f4d8c)**( psk = ,  pskIdent = , ) <br>Convert a pre-shared key (PSK) and its corresponding identity. |
|  | **[convertPSKandID](#a76d4c2acca371e82249f050c1b2c56a0)**( psk = ,  pskIdent = , ) <br>Convert a pre-shared key (PSK) and its corresponding identity. |
|  | **[convertPSKTable](#afd308f593e5bea36e102f005e87971e5)**( psk_table_name = , ) <br>Convert a pre-shared key (PSK) table file. |
|  | **[convertPSKTable](#a1ec5f5078e707d69c4c0db15a830c359)**( psk_table_name = , ) <br>Convert a pre-shared key (PSK) table file. |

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
explicit  TinyGsmSSL(  = ,   = 0, )
```



#### functionloadCertificate
<a id="a37576ebb1da4957d50bfdb00d7bfb5d4"></a>

```cpp
 loadCertificate( certificateName = ,  cert = ,  len = , )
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
 loadCertificate( certificateName = ,  cert = ,  len = , )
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
 deleteCertificate( filename = , )
```


NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### functiondeleteCertificate
<a id="a50207a925b9fa646d3f9a1656a62339c"></a>

```cpp
 deleteCertificate( filename = , )
```


NOTE: The functions for deleting a certificate rarely depend on the certificate type.

- **Parameters**:
  - **filename** The name of the certificate file to delete.
- **Return**: True if the certificate was successfully deleted, false otherwise.

#### functionprintCertificate
<a id="a3d084d7193a77544042f263ea44d0153"></a>

```cpp
 printCertificate( filename = ,  print_stream = , )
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
 printCertificate( filename = ,  print_stream = , )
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
 convertCertificate( cert_type = ,  filename = , )
```


For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### functionconvertCertificate
<a id="a3640a3173c6e6922da1158bfd5c64d87"></a>

```cpp
 convertCertificate( cert_type = ,  filename = , )
```


For many (but not all!) modules, the certificate must be "converted" from a file stored somewhere in the flash file system into a certificate ready to be used by the connection.

- **Parameters**:
  - **cert_type** The type of the certificate.
  - **filename** The name of the certificate file.
- **Return**: True if the certificate was successfully converted, false otherwise.

#### functionconvertCACertificate
<a id="a29a6ab204f3b19dab26a859590808e8f"></a>

```cpp
 convertCACertificate( ca_cert_name = , )
```



- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### functionconvertCACertificate
<a id="adb2c04b1aa22588531971b67806e5163"></a>

```cpp
 convertCACertificate( ca_cert_name = , )
```



- **Parameters**:
  - **ca_cert_name** The name of the CA certificate file.
- **Return**: True if the CA certificate was successfully converted, false otherwise.

#### functionconvertClientCertificates
<a id="ac88c474323560ed3772a6486dad3b2fa"></a>

```cpp
 convertClientCertificates( client_cert_name = ,  client_cert_key = , )
```


In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### functionconvertClientCertificates
<a id="ab48d59377e67ea59e77a7bf342670853"></a>

```cpp
 convertClientCertificates( client_cert_name = ,  client_cert_key = , )
```


In some cases, the two parts of the client certificate (the certificate itself and the key to it) need to be converted together.

- **Parameters**:
  - **client_cert_name** The name of the client certificate file.
  - **client_cert_key** The name of the client certificate key file.
- **Return**: True if the client certificate and key were successfully converted, false otherwise.

#### functionconvertPSKandID
<a id="a5feec123351eb37fcad6c69c872f4d8c"></a>

```cpp
 convertPSKandID( psk = ,  pskIdent = , )
```


In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### functionconvertPSKandID
<a id="a76d4c2acca371e82249f050c1b2c56a0"></a>

```cpp
 convertPSKandID( psk = ,  pskIdent = , )
```


In some cases, the two parts of the pre-shared key (the PSK itself and the identity assigned to it) need to be converted together.

- **Parameters**:
  - **psk** The pre-shared key.
  - **pskIdent** The identity assigned to the pre-shared key (also called identifier hint or hint).
- **Return**: True if the PSK and identity were successfully converted, false otherwise.

#### functionconvertPSKTable
<a id="afd308f593e5bea36e102f005e87971e5"></a>

```cpp
 convertPSKTable( psk_table_name = , )
```


In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

#### functionconvertPSKTable
<a id="a1ec5f5078e707d69c4c0db15a830c359"></a>

```cpp
 convertPSKTable( psk_table_name = , )
```


In some cases, a PSK table file needs to be converted into a format usable by the modem for SSL connections.

- **Parameters**:
  - **psk_table_name** The name of the PSK table file.
- **Return**: True if the PSK table was successfully converted, false otherwise.

-------------------------------

Generated by [Doxygen](https://www.doxygen.nl) and [m.css](https://mcss.mosra.cz/) with templates from [doxybook2](https://github.com/matusnovak/doxybook2)
Updated on 2026-09-11
