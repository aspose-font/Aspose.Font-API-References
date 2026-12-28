---
title: "System::Get yöntemi"
linktitle: "Al"
second_title: "Aspose.Font C++ için"
description: "System::Get yöntemi. Verilen tuple'ın N'inci elemanını almak için işlev. C++'ta temel nesne için aşırı yükleme."
type: docs
weight: 22300
url: /tr/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


Verilen tuple'ın N'inci elemanını almak için işlev. Temel nesne için aşırı yükleme.

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| Parametre | Açıklama |
| --- | --- |
| N | eleman indeksi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nesne | const SharedPtr\<Object\>\& | incelenecek nesne. |

### ReturnValue

N'inci demet öğesinin nesne olarak dönüştürülmüş değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


Verilen demetten N'inci öğeyi alacak işlev. Paylaşımlı işaretçiler için aşırı yük.

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| Parametre | Açıklama |
| --- | --- |
| N | eleman indeksi. |
| T | incelenen nesnenin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nesne | const SharedPtr\<T\>\& | incelenecek nesne. |

### ReturnValue

N'inci demet öğesinin değeri.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


Verilen demetten N'inci öğeyi alacak işlev. Deconstruct yöntemi olan nesneler için aşırı yük.

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| Parametre | Açıklama |
| --- | --- |
| N | eleman indeksi. |
| T | incelenen nesnenin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| nesne | const T\& | incelenecek nesne. |

### ReturnValue

N'inci demet öğesinin değeri.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


Değer demetinin N'inci öğesini alır.

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| Parametre | Açıklama |
| --- | --- |
| N | eleman indeksi. |
| Argümanlar | demet öğeleri. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| demet | const ValueTuple\<Args...\>\& | öğesini alınacak demet. |

### ReturnValue

N'inci demet öğesinin değeri.

## Ayrıca Bakınız

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


collection[index] ifadeleri için uygulama.

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| Parametre | Açıklama |
| --- | --- |
| T | Koleksiyon türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| koleksiyon | T\& | Koleksiyon nesnesi. |
| index | const Index\& | Türü [System.Index](../index/) olan öğe indeksi. |

### ReturnValue

Hesaplanan ofstaki koleksiyon öğesi.

## Ayrıca Bakınız

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


Sağlanan aralıkla tanımlanan belirtilen koleksiyonun bir dilimini döndürür.

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| koleksiyon | T\& | Dilimini alacağınız koleksiyon. |
| aralık | const Range\& | Dilim sınırlarını belirten aralık. |

### ReturnValue

Hesaplanan başlangıç ofseti ve uzunluktan koleksiyonun bir görünümü veya dilimi.

## Ayrıca Bakınız

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
