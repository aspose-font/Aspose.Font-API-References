---
title: "System::Array::IndexOf yöntemi"
linktitle: "IndexOf"
second_title: "Aspose.Font C++ için"
description: "System::Array::IndexOf yöntemi. Dizide belirtilen öğenin ilk ortaya çıkışının indeksini belirler C++'ta."
type: docs
weight: 2900
url: /tr/cpp/system/array/indexof/
---
## Array::IndexOf(const T\&) const method


Dizide belirtilen öğenin ilk ortaya çıkışının indeksini belirler.

```cpp
virtual int System::Array<T>::IndexOf(const T &item) const override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| öğe | const T\& | Belirlenmesi gereken öğe indeksi |

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&) method


Dizide belirtilen öğenin ilk oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value)
```


| Parametre | Açıklama |
| --- | --- |
| ArrayType | Hedef dizideki öğelerin tipi |
| ValueType | Dizide aranacak öğenin tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | const ArrayPtr\<ArrayType\>\& | [Array](../) içinde belirtilen öğeyi aramak için |
| value | const ValueType& | Belirlenmesi gereken öğe indeksi |

### ReturnValue

[Index](../../index/) of the first occurrence specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int) method


Belirtilen dizinden başlayarak dizide belirtilen öğenin ilk oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex)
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

### ReturnValue

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::IndexOf(const ArrayPtr\<ArrayType\>\&, const ValueType\&, int, int) method


Başlangıç dizini ve aralıktaki öğe sayısı ile belirtilen dizi aralığında, belirtilen öğenin ilk oluşumunun dizinini belirler.

```cpp
template<typename ArrayType,typename ValueType> static int System::Array<T>::IndexOf(const ArrayPtr<ArrayType> &arr, const ValueType &value, int startIndex, int count)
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

[Index](../../index/) of the first occurrence of the specified item if the item is found, otherwise -1

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [ValueType](../valuetype/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
