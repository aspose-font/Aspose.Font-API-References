---
title: "System::Ref yöntemi"
linktitle: "Ref"
second_title: "Aspose.Font C++ için"
description: "System::Ref yöntemi. Ref(std::ref(DynamicWeakPtr)) işlevinin C++'ta çalışmasını sağlamak için bir sarmalayıcı."
type: docs
weight: 38700
url: /tr/cpp/system/ref/
---
## System::Ref(const std::reference_wrapper\<T\>\&) method


Ref(std::ref(DynamicWeakPtr)) işlevinin çalışmasını sağlamak için bir sarmalayıcı.

```cpp
template<typename T> decltype(Ref(std::declval<T &>())) System::Ref(const std::reference_wrapper<T> &wrapper)
```


| Parametre | Açıklama |
| --- | --- |
| T | Referans alınan tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sarmalayıcı | const std::reference_wrapper\<T\>\& | std wrapper'ı açmak için. |

### ReturnValue

[System](../) içinde tanımlı referans türü, std içinde değil.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Ref(DynamicWeakPtr\<T, trunkMode, weakLeafs...\>\&) method


[DynamicWeakPtr](../dynamicweakptr/) nesnesine referans oluşturur. Çevirmen tarafından fonksiyon argümanlarını referans olarak geçirirken kullanılır.

```cpp
template<typename T,SmartPtrMode,unsigned int ...> DynamicWeakPtr<T, trunkMode, weakLeafs...>::Reference System::Ref(DynamicWeakPtr<T, trunkMode, weakLeafs...> &ptr)
```


| Parametre | Açıklama |
| --- | --- |
| T | İşaret edilen tip. |
| trunkMode | Akıllı işaretçinin kendisinin modu. |
| weakLeafs | SetTemplateWeakPtr yönteminin çağrılması gereken şablon argümanlarının indeksleri. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| ptr | DynamicWeakPtr\<T, trunkMode, weakLeafs...\>\& | Referans oluşturulacak akıllı işaretçi. |

### ReturnValue

Akıllı işaretçi referansı.

## Ayrıca Bakınız

* Class [DynamicWeakPtr](../dynamicweakptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Ref(T\&) method


Nesnelere referans edinmek için yardımcı işlev. Atamaların ardından [System::DynamicWeakPtr](../dynamicweakptr/) referans verilen nesneyi güncellemesini garanti etmek için kullanılır.

```cpp
template<typename T> T & System::Ref(T &value)
```


| Parametre | Açıklama |
| --- | --- |
| T | Referans oluşturulacak tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | T\& | Referans oluşturulacak değer. |

### ReturnValue

Bu fonksiyona geçirilen değere referans.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
