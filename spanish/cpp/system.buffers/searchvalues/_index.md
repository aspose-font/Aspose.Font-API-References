---
title: "Clase System::Buffers::SearchValues"
linktitle: "SearchValues"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::SearchValues. Proporciona un conjunto inmutable y de solo lectura de valores optimizado para búsquedas eficientes. Los valores se almacenan en un conjunto hash, por lo que Contains() realiza una búsqueda promedio O(1) en C++."
type: docs
weight: 900
url: /es/cpp/system.buffers/searchvalues/
---
## SearchValues class


Proporciona un conjunto inmutable y de solo lectura de valores optimizado para búsquedas eficientes. Los valores se almacenan en un conjunto hash, por lo que [Contains()](./contains/) realiza una búsqueda promedio O(1).

```cpp
template<typename T>class SearchValues : public System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los valores a buscar. |
## Métodos

| Método | Descripción |
| --- | --- |
| [Contains](./contains/)(T) const | Determina si el valor especificado está contenido en el conjunto. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Crea una instancia de [SearchValues](./) a partir del conjunto de valores especificado. |
| [SearchValues](./searchvalues/)() | Construye una instancia vacía de [SearchValues](./). |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
