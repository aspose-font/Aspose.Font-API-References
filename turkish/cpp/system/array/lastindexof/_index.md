---
title: "System::Array::LastIndexOf yöntemi"
linktitle: "LastIndexOf"
second_title: "Aspose.Font C++ için"
description: "System::Array::LastIndexOf yöntemi. C++'de başlangıç indeksi ve aralıktaki eleman sayısı ile belirtilen aralıkta, belirtilen öğenin son oluşumunun indeksini belirler."
type: docs
weight: 5700
url: /tr/cpp/system/array/lastindexof/
---
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


Başlangıç dizini ve aralıktaki öğe sayısı ile belirtilen dizi aralığında, belirtilen öğenin son oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
```


| Parametre | Açıklama |
| --- | --- |
| ArrayType | Hedef dizideki öğelerin tipi |
| ValueType | Dizide aranacak öğenin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) içinde belirtilen öğeyi aramak için |
| value | const ValueType& | Belirlenmesi gereken öğe indeksi |
| startIndex | int | [Index](../../index/) aramanın başlatıldığı yer |
| sayım | int | Aranacak aralıktaki eleman sayısı |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


Dizide belirtilen öğenin son oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value)
```


| Parametre | Açıklama |
| --- | --- |
| ArrayType | Hedef dizideki öğelerin tipi |
| ValueType | Dizide aranacak öğenin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) içinde belirtilen öğeyi aramak için |
| value | const ValueType& | Belirlenmesi gereken öğe indeksi |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::LastIndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


Belirtilen dizinden başlayarak dizide belirtilen öğenin son oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::LastIndexOf(const ArrayPtr<ArrayType> &items, const ValueType &value, int startIndex)
```


| Parametre | Açıklama |
| --- | --- |
| ArrayType | Hedef dizideki öğelerin tipi |
| ValueType | Dizide aranacak öğenin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| items | const ArrayPtr\<ArrayType\>\& | [Array](../) içinde belirtilen öğeyi aramak için |
| value | const ValueType& | Belirlenmesi gereken öğe indeksi |
| startIndex | int | [Index](../../index/) aramanın başlatıldığı yer |

### ReturnValue

[Index](../../index/) of the last occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
