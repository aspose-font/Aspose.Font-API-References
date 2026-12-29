---
title: "Método System::Text::CodePagesEncodingProvider::GetEncoding"
linktitle: "GetEncoding"
second_title: "Aspose.Font para C++"
description: "Método System::Text::CodePagesEncodingProvider::GetEncoding. Obtiene la codificación asociada con el nombre especificado en C++."
type: docs
weight: 200
url: /es/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Obtiene la codificación asociada con el nombre especificado.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | const String\& | El nombre de la codificación a recuperar. |

### ReturnValue

Un puntero compartido al objeto [Encoding](../../encoding/) asociado con el nombre especificado, o nullptr si la codificación no es compatible con este proveedor.
## Observaciones



Sobrescribe el método de la clase base para proporcionar la resolución de codificación específica de la página de códigos.

## Ver también

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Obtiene la codificación asociada con el identificador de página de códigos especificado.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| codepage | int | El identificador de página de códigos de la codificación a recuperar. |

### ReturnValue

Un puntero compartido al objeto [Encoding](../../encoding/) asociado con la página de códigos especificada, o nullptr si la codificación no es compatible con este proveedor.
## Observaciones



Sobrescribe el método de la clase base para proporcionar la resolución de codificación específica de la página de códigos.

## Ver también

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
