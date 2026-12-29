---
title: "System::Array::CopyTo metodu"
linktitle: "CopyTo"
second_title: "Aspose.Font C++ için"
description: "System::Array::CopyTo metodu. Geçerli dizinin tüm öğelerini belirtilen hedef diziye kopyalar. Öğeler, C++'ta arrayIndex argümanı tarafından belirtilen indeks'ten başlayarak hedef diziye eklenir."
type: docs
weight: 900
url: /tr/cpp/system/array/copyto/
---
## Array::CopyTo(ArrayPtr\<T\>, int) method


Mevcut dizinin tüm öğelerini belirtilen hedef diziye kopyalar. Öğeler, arrayIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir.

```cpp
virtual void System::Array<T>::CopyTo(ArrayPtr<T> arr, int arrayIndex) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arr | ArrayPtr\<T\> | Hedef dizi |
| arrayIndex | int | [Index](../../index/) hedef dizide kopyalanan öğelerin eklenmeye başlanacağı indeks |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t) const method


Mevcut dizinin tüm öğelerini belirtilen hedef diziye kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t dstIndex) const
```


| Parametre | Açıklama |
| --- | --- |
| DstType | Hedef dizi içindeki öğelerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | Hedef dizi |
| dstIndex | int64_t | [Index](../../index/) hedef dizide kopyalanan öğelerin eklenmeye başlanacağı indeks |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const ArrayPtr\<DstType\>\&, int64_t, int64_t, int64_t) const method


Belirtilen sayıda öğeyi, belirtilen konumdan başlayarak mevcut diziden belirtilen hedef diziye kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef diziye eklenir.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const ArrayPtr<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| Parametre | Açıklama |
| --- | --- |
| DstType | Hedef dizi içindeki öğelerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dstArray | const ArrayPtr\<DstType\>\& | Hedef dizi |
| srcIndex | int64_t | [Index](../../index/) kaynak dizide öğelerin kopyalanmaya başlanacağı indeks |
| dstIndex | int64_t | [Index](../../index/) hedef dizide kopyalanan öğelerin eklenmeye başlanacağı indeks |
| sayım | int64_t | Kopyalanacak öğelerin sayısı |

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t) const method


Mevcut dizinin tüm öğelerini belirtilen hedef dizi görünümüne kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef dizi görünümüne eklenir.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t dstIndex) const
```


| Parametre | Açıklama |
| --- | --- |
| DstType | Hedef dizi görünümündeki öğelerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | Hedef dizi görünümü |
| dstIndex | int64_t | [Index](../../index/) hedef dizi görünümünde kopyalanan öğelerin eklenmeye başlanacağı indeks |

## Ayrıca Bakınız

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Array::CopyTo(const System::Details::ArrayView\<DstType\>\&, int64_t, int64_t, int64_t) const method


Belirtilen sayıda öğeyi, belirtilen konumdan başlayarak mevcut diziden belirtilen hedef dizi görünümüne kopyalar. Öğeler, dstIndex argümanı tarafından belirtilen indeksten başlayarak hedef dizi görünümüne eklenir.

```cpp
template<typename DstType> void System::Array<T>::CopyTo(const System::Details::ArrayView<DstType> &dstArray, int64_t srcIndex, int64_t dstIndex, int64_t count) const
```


| Parametre | Açıklama |
| --- | --- |
| DstType | Hedef dizi görünümündeki öğelerin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dstArray | const System::Details::ArrayView\<DstType\>\& | Hedef dizi görünümü |
| srcIndex | int64_t | [Index](../../index/) kaynak dizide öğelerin kopyalanmaya başlanacağı indeks |
| dstIndex | int64_t | [Index](../../index/) hedef dizi görünümünde kopyalanan öğelerin eklenmeye başlanacağı indeks |
| sayım | int64_t | Kopyalanacak öğelerin sayısı |

## Ayrıca Bakınız

* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
