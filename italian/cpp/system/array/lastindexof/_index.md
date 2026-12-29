---
title: "System::Array::LastIndexOf metodo"
linktitle: "LastIndexOf"
second_title: "Aspose.Font per C++"
description: "System::Array::LastIndexOf metodo. Determina l'indice dell'ultima occorrenza dell'elemento specificato in un intervallo di elementi dell'array specificato dall'indice di partenza e dal numero di elementi nell'intervallo in C++."
type: docs
weight: 5700
url: /it/cpp/system/array/lastindexof/
---
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


Determina l'indice dell'ultima occorrenza dell'elemento specificato in un intervallo di elementi dell'array specificato dall'indice di inizio e dal numero di elementi nell'intervallo.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| Parametro | Descrizione |
| --- | --- |
| ArrayType | Tipo degli elementi nell'array di destinazione |
| ValueType | tipo dell'elemento da cercare nell'array |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) per cercare l'elemento specificato in |
| valore | const ValueType\& | Indice dell'elemento da determinare |
| startIndex | int | [Index](../../index/) all'indice a cui inizia la ricerca |
| count | int | Numero di elementi dell'intervallo in cui cercare |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


Determina l'indice dell'ultima occorrenza dell'elemento specificato nell'array.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value)
```


| Parametro | Descrizione |
| --- | --- |
| ArrayType | Tipo degli elementi nell'array di destinazione |
| ValueType | tipo dell'elemento da cercare nell'array |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) per cercare l'elemento specificato in |
| valore | const ValueType\& | Indice dell'elemento da determinare |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


Determina l'indice dell'ultima occorrenza dell'elemento specificato nell'array a partire dall'indice specificato.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value, int startIndex)
```


| Parametro | Descrizione |
| --- | --- |
| ArrayType | Tipo degli elementi nell'array di destinazione |
| ValueType | tipo dell'elemento da cercare nell'array |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) per cercare l'elemento specificato in |
| valore | const ValueType\& | Indice dell'elemento da determinare |
| startIndex | int | [Index](../../index/) all'indice a cui inizia la ricerca |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Vedi anche

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
