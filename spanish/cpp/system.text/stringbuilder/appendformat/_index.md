---
title: "System::Text::StringBuilder::AppendFormat método"
linktitle: "AppendFormat"
second_title: "Aspose.Font para C++"
description: "System::Text::StringBuilder::AppendFormat método. Añade una cadena formateada al builder en C++."
type: docs
weight: 400
url: /es/cpp/system.text/stringbuilder/appendformat/
---
## StringBuilder::AppendFormat(const SharedPtr\<IFormatProvider\>\&, const String\&, const TArgs\&...) method


Adjunta una cadena formateada al builder.

```cpp
template<class...> StringBuilder * System::Text::StringBuilder::AppendFormat(const SharedPtr<IFormatProvider> &fp, const String &format, const TArgs &... args)
```


| Parámetro | Descripción |
| --- | --- |
| TArgs | Tipo de argumentos. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| fp | const SharedPtr\<IFormatProvider\>\& | Proveedor de formato; ignorado. |
| formato | const String\& | Cadena de formato. |
| args | const TArgs\&... | Argumentos para insertar en las posiciones de la cadena de formato. |

### ReturnValue

Este puntero.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IFormatProvider](../../../system/iformatprovider/)
* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::AppendFormat(const String\&, const TArgs\&...) method


Adjunta una cadena formateada al builder.

```cpp
template<class...> StringBuilder * System::Text::StringBuilder::AppendFormat(const String &format, const TArgs &... args)
```


| Parámetro | Descripción |
| --- | --- |
| TArgs | Tipo de argumentos. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| formato | const String\& | Cadena de formato. |
| args | const TArgs\&... | Argumentos para insertar en las posiciones de la cadena de formato. |

### ReturnValue

Este puntero.

## Ver también

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
