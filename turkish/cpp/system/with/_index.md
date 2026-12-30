---
title: "System::With yöntemi"
linktitle: "With"
second_title: "Aspose.Font C++ için"
description: "System::With yöntemi. C++'de referans kaydını kopyalar ve ona başlatıcı fonktör uygular."
type: docs
weight: 42200
url: /tr/cpp/system/with/
---
## System::With(const SharedPtr\<T\>\&, const A\&) method


Referans kaydını kopyalar ve ona başlatıcı fonktör uygular.

```cpp
template<typename T,typename A> SharedPtr<T> System::With(const SharedPtr<T> &record, const A &initializer)
```


| Parametre | Açıklama |
| --- | --- |
| T | Kopyalanacak kayıt tipi. |
| A | Başlatma fonktör tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kayıt | const SharedPtr\<T\>\& | Kopyalanıp başlatılacak nesneye paylaşımlı gösterici. |
| başlatıcı | const A\\& | Kayıt kopyasına uygulanan başlatma fonktörü. |

### ReturnValue

Kopyalanmış kayda paylaşımlı gösterici.

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::With(const T\&, const A\&) method


Yapı kaydını kopyalar ve ona başlatıcı fonktörünü uygular.

```cpp
template<typename T,typename A> T System::With(const T &record, const A &initializer)
```


| Parametre | Açıklama |
| --- | --- |
| T | Kopyalanacak kayıt tipi. |
| A | Başlatma fonktör tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kayıt | const T\& | Kopyalanıp başlatılacak kayıt. |
| başlatıcı | const A\\& | Kayıt kopyasına uygulanan başlatma fonktörü. |

### ReturnValue

Kopyalanmış kayıt.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
