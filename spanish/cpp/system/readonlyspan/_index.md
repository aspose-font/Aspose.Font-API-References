---
title: "Clase System::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font para C++"
description: "Clase System::ReadOnlySpan. Referencia para usar dentro de la clase Span en C++."
type: docs
weight: 6100
url: /es/cpp/system/readonlyspan/
---
## ReadOnlySpan class


Referencia para usar dentro de la clase [Span](../span/).

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos en el span. Esta clase proporciona una forma segura de tipos para trabajar con secuencias contiguas de objetos en modo solo lectura. Puede usarse para envolver matrices, matrices en pila o punteros sin procesar mientras se mantiene la verificación de límites. El [ReadOnlySpan](./) no posee la memoria a la que apunta; solo es una vista de la memoria existente. |
## Métodos

| Método | Descripción |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Construye un span de solo lectura vacío. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Construye un span de solo lectura a partir de un span regular. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Construye un span de solo lectura a partir de un literal de cadena. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Convierte una matriz a un [ReadOnlySpan](./). |
## Observaciones


Representa una región contigua de solo lectura de memoria arbitraria.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
