---
title: "System::Text::EncodingProvider::GetEncoding método"
linktitle: "GetEncoding"
second_title: "Aspose.Font para C++"
description: "System::Text::EncodingProvider::GetEncoding método. Obtiene la codificación asociada con el nombre especificado en C++."
type: docs
weight: 100
url: /es/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Obtiene la codificación asociada con el nombre especificado.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | const String\& | El nombre de la codificación a recuperar. |

### ReturnValue

Un puntero compartido al objeto [Encoding](../../encoding/) asociado con el nombre especificado, o nullptr si la codificación no es compatible con este proveedor.
## Observaciones



Este método está destinado a ser sobrescrito en una clase derivada.

## Ver también

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Obtiene la codificación asociada con el identificador de página de códigos especificado.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| codepage | int | El identificador de página de códigos de la codificación a recuperar. |

### ReturnValue

Un puntero compartido al objeto [Encoding](../../encoding/) asociado con la página de códigos especificada, o nullptr si la codificación no es compatible con este proveedor.
## Observaciones



Este método está destinado a ser sobrescrito en una clase derivada.

## Ver también

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
