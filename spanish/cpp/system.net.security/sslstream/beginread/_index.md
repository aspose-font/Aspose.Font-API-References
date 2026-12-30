---
title: "System::Net::Security::SslStream::BeginRead method"
linktitle: "BeginRead"
second_title: "Aspose.Font para C++"
description: "System::Net::Security::SslStream::BeginRead method. Inicia una operación de lectura asíncrona en C++."
type: docs
weight: 300
url: /es/cpp/system.net.security/sslstream/beginread/
---
## SslStream::BeginRead method


Inicia una operación de lectura asíncrona.

```cpp
System::SharedPtr<IAsyncResult> System::Net::Security::SslStream::BeginRead(System::ArrayPtr<uint8_t> buffer, int32_t offset, int32_t count, AsyncCallback asyncCallback, System::SharedPtr<Object> asyncState) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | System::ArrayPtr\<uint8_t\> | La matriz de bytes de la que se leerán los datos. |
| desplazamiento | int32_t | El desplazamiento en bytes en la matriz especificada. |
| conteo | int32_t | El número de bytes a leer. |
| asyncCallback | AsyncCallback | Una devolución de llamada que se invocará cuando la operación se complete. |
| asyncState | System::SharedPtr\<Object\> | Datos proporcionados por el usuario utilizados para identificar de forma única cada operación de lectura asíncrona. |

### ReturnValue

Un objeto [IAsyncResult](../../../system/iasyncresult/) que representa la operación de lectura asíncrona iniciada.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IAsyncResult](../../../system/iasyncresult/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [AsyncCallback](../../../system/asynccallback/)
* Class [SslStream](../)
* Namespace [System::Net::Security](../../)
* Library [Aspose.Font for C++](../../../)
