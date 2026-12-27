---
title: "Aspose::Font::CffDataProviders::StringIndexDataProvider class"
linktitle: "StringIndexDataProvider"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::CffDataProviders::StringIndexDataProvider class. Declara la funcionalidad para acceder a la estructura CFF String INDEX en C++."
type: docs
weight: 700
url: /es/cpp/aspose.font.cffdataproviders/stringindexdataprovider/
---
## StringIndexDataProvider class


Declara la funcionalidad para acceder a la estructura CFF String INDEX.

```cpp
class StringIndexDataProvider : public Aspose::Font::CffDataProviders::ICffIndexDataProvider
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [AddString](./addstring/)(const System::String\&) | Agrega una cadena a la estructura CFF String INDEX. |
| virtual [get_Count](./get_count/)() | El número de objetos en la estructura CFF INDEX. |
| virtual [GetRawBytes](./getrawbytes/)() | Obtiene todos los bytes de la estructura CFF INDEX. |
| virtual [GetString](./getstring/)(int32_t) | Obtiene la cadena en el índice especificado de la estructura CFF String INDEX. |
| virtual [idx_get](./idx_get/)(int32_t) | Obtiene/establece la cadena en el índice especificado. |
| virtual [idx_set](./idx_set/)(int32_t, System::String) | Obtiene/establece la cadena en el índice especificado. |
| virtual [RemoveString](./removestring/)(int32_t) | Elimina la cadena de la estructura CFF String Index en el índice especificado. |
| virtual [SetString](./setstring/)(const System::String\&, int32_t) | Establece la cadena en la estructura CFF String Index en el índice especificado. |
## Ver también

* Class [ICffIndexDataProvider](../icffindexdataprovider/)
* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
