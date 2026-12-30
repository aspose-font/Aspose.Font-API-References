---
title: "System::Buffer::BlockCopy método"
linktitle: "BlockCopy"
second_title: "Aspose.Font para C++"
description: "System::Buffer::BlockCopy método. Interpreta dos arrays tipados especificados como arrays crudos de bytes y copia datos de uno a otro en C++."
type: docs
weight: 100
url: /es/cpp/system/buffer/blockcopy/
---
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos del array de origen |
| TDst | El tipo de elementos del array de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | El array de origen |
| srcOffset | int | Un desplazamiento de bytes en la matriz fuente donde comienza la copia |
| dst | const SharedPtr\<Array\<TDst\>\>\& | La matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos del array de origen |
| TDst | El tipo de elementos de la vista de la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | El array de origen |
| srcOffset | int | Un desplazamiento de bytes en la matriz fuente donde comienza la copia |
| dst | const System::Details::ArrayView\<TDst\>\& | La vista de la matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la vista de la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<Array\<TSrc\>\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const SharedPtr<Array<TSrc>> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos del array de origen |
| TDst | El tipo de elementos de la matriz de pila de destino |
| ND | El tamaño de la matriz de pila de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const SharedPtr\<Array\<TSrc\>\>\& | El array de origen |
| srcOffset | int | Un desplazamiento de bytes en la matriz fuente donde comienza la copia |
| dst | const System::Details::StackArray\<TDst, ND\>\& | La matriz de pila de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de pila de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const SharedPtr\<ArrayBase\>\&, int, const SharedPtr\<ArrayBase\>\&, int, int) method


Interpreta dos matrices especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
static void System::Buffer::BlockCopy(const SharedPtr<ArrayBase> &src, int srcOffset, const SharedPtr<ArrayBase> &dst, int dstOffset, int count)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const SharedPtr\<ArrayBase\>\& | El array de origen |
| srcOffset | int | Un desplazamiento de bytes en la matriz fuente donde comienza la copia |
| dst | const SharedPtr\<ArrayBase\>\& | La matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [ArrayBase](../../arraybase/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos de la vista de la matriz fuente |
| TDst | El tipo de elementos del array de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | La vista de la matriz fuente |
| srcOffset | int | Un desplazamiento de bytes en la vista de la matriz fuente donde comienza la copia |
| dst | const SharedPtr\<Array\<TDst\>\>\& | La matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::ArrayView\<TSrc\>\&, int, const System::Details::ArrayView\<TDst\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,typename TDst> static void System::Buffer::BlockCopy(const System::Details::ArrayView<TSrc> &src, int srcOffset, const System::Details::ArrayView<TDst> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos de la vista de la matriz fuente |
| TDst | El tipo de elementos de la vista de la matriz de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const System::Details::ArrayView\<TSrc\>\& | La vista de la matriz fuente |
| srcOffset | int | Un desplazamiento de bytes en la vista de la matriz fuente donde comienza la copia |
| dst | const System::Details::ArrayView\<TDst\>\& | La vista de la matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la vista de la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const SharedPtr\<Array\<TDst\>\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,std::size_t,typename TDst> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const SharedPtr<Array<TDst>> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos de la matriz de pila fuente |
| NS | El tamaño de la matriz de pila fuente |
| TDst | El tipo de elementos del array de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | La matriz de pila de origen |
| srcOffset | int | Un desplazamiento de byte en la tho matriz de pila de origen en el que comienza la copia |
| dst | const SharedPtr\<Array\<TDst\>\>\& | La matriz de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const System::Details::StackArray\<TSrc, NS\>\&, int, const System::Details::StackArray\<TDst, ND\>\&, int, int) method


Interpreta dos matrices tipadas especificadas como matrices de bytes sin procesar y copia datos de una a otra.

```cpp
template<typename TSrc,std::size_t,typename TDst,std::size_t> static void System::Buffer::BlockCopy(const System::Details::StackArray<TSrc, NS> &src, int srcOffset, const System::Details::StackArray<TDst, ND> &dst, int dstOffset, int count)
```


| Parámetro | Descripción |
| --- | --- |
| TSrc | El tipo de elementos de la matriz de pila fuente |
| NS | El tamaño de la matriz de pila fuente |
| TDst | El tipo de elementos de la matriz de pila de destino |
| ND | El tamaño de la matriz de pila de destino |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const System::Details::StackArray\<TSrc, NS\>\& | La matriz de pila de origen |
| srcOffset | int | Un desplazamiento de byte en la tho matriz de pila de origen en el que comienza la copia |
| dst | const System::Details::StackArray\<TDst, ND\>\& | La matriz de pila de destino |
| dstOffset | int | Un desplazamiento de bytes en la matriz de pila de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::BlockCopy(const uint8_t *, int, uint8_t *, int, int) method


Copia un número especificado de bytes del búfer de origen al búfer de destino.

```cpp
static void System::Buffer::BlockCopy(const uint8_t *src, int srcOffset, uint8_t *dst, int dstOffset, int count)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| src | const uint8_t * | Puntero al búfer de origen |
| srcOffset | int | Un desplazamiento de byte en el búfer de origen en el que comienza la copia |
| dst | uint8_t * | Puntero al búfer de destino |
| dstOffset | int | Un desplazamiento de byte en el búfer de destino en el que comenzar a insertar datos |
| conteo | int | El número de bytes a copiar |

## Ver también

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
