---
title: "System::Array::CopyTo método"
linktitle: "CopyTo"
second_title: "Aspose.Font para C++"
description: "System::Array::CopyTo método. Copia todos los elementos de la matriz actual al arreglo de destino especificado. Los elementos se insertan en la matriz de destino comenzando en el índice especificado por el argumento arrayIndex en C++."
type: docs
weight: 900
url: /es/cpp/system/array/copyto/
---
## Array::CopyTo(ArrayPtr\<T\>, int) method


Copia todos los elementos de la matriz actual a la matriz destino especificada. Los elementos se insertan en la matriz destino comenzando en el índice especificado por el argumento arrayIndex.

```cpp
virtual void System::Array<T>::CopyTo(ArrayPtr<T> arr, int arrayIndex) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arr | ArrayPtr\<T\> | Matriz de destino |
| arrayIndex | int | [Index](../../index/) en la matriz de destino donde comenzar a insertar los elementos copiados |

## Ver también

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t) const method


Copia todos los elementos de la matriz actual a la matriz destino especificada. Los elementos se insertan en la matriz destino comenzando en el índice especificado por el argumento dstIndex.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t dstIndex) const
```


| Parámetro | Descripción |
| --- | --- |
| DstType | Tipo de elementos en la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | Matriz de destino |
| dstIndex | int64_t | [Index](../../index/) en la matriz de destino donde comenzar a insertar los elementos copiados |

## Ver también

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t, int64_t, int64_t) const method


Copia un número especificado de elementos de la matriz actual que comienza en la posición especificada a la matriz destino especificada. Los elementos se insertan en la matriz destino comenzando en el índice especificado por el argumento dstIndex.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| Parámetro | Descripción |
| --- | --- |
| DstType | Tipo de elementos en la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | Matriz de destino |
| srcIndex | int64_t | [Index](../../index/) en la matriz de origen donde comenzar a copiar los elementos |
| dstIndex | int64_t | [Index](../../index/) en la matriz de destino donde comenzar a insertar los elementos copiados |
| conteo | int64_t | Número de elementos a copiar |

## Ver también

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t) const method


Copia todos los elementos de la matriz actual a la vista de la matriz destino especificada. Los elementos se insertan en la vista de la matriz destino comenzando en el índice especificado por el argumento dstIndex.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t dstIndex) const
```


| Parámetro | Descripción |
| --- | --- |
| DstType | Tipo de elementos en la vista de la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | Vista de la matriz de destino |
| dstIndex | int64_t | [Index](../../index/) en la vista de la matriz de destino donde comenzar a insertar los elementos copiados |

## Ver también

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t, int64_t, int64_t) const method


Copia un número especificado de elementos de la matriz actual que comienza en la posición especificada a la vista de la matriz destino especificada. Los elementos se insertan en la vista de la matriz destino comenzando en el índice especificado por el argumento dstIndex.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| Parámetro | Descripción |
| --- | --- |
| DstType | Tipo de elementos en la vista de la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | Vista de la matriz de destino |
| srcIndex | int64_t | [Index](../../index/) en la matriz de origen donde comenzar a copiar los elementos |
| dstIndex | int64_t | [Index](../../index/) en la vista de la matriz de destino donde comenzar a insertar los elementos copiados |
| conteo | int64_t | Número de elementos a copiar |

## Ver también

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
