---
title: "System::MakeSharedPtr yöntemi"
linktitle: "PaylaşımlıGöstericiOluştur"
second_title: "Aspose.Font C++ için"
description: "System::MakeSharedPtr yöntemi. Ham işaretçiyi akıllı işaretçiye dönüştürür. const işaretçiler için aşırı yükleme. Örneğin, C# yöntemlerinde ''this'' değişkeninin C++'da const olarak çevrildiği durumlarda faydalıdır."
type: docs
weight: 26700
url: /tr/cpp/system/makesharedptr/
---
## System::MakeSharedPtr(const X *) method


Ham işaretçiyi akıllı işaretçiye dönüştürür. const işaretçiler için aşırı yükleme. Örneğin, C# yöntemlerinde 'this' değişkeninin const olarak çevrildiği durumlarda faydalıdır.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(const X *p)
```


| Parametre | Açıklama |
| --- | --- |
| X | İşaret edilen tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| p | const X * | Nesneye ham gösterici. |

### ReturnValue

Nesneye paylaşımlı akıllı işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::MakeSharedPtr(X *) method


Ham işaretçiyi akıllı işaretçiye dönüştürür.

```cpp
template<class X> SmartPtr<X> System::MakeSharedPtr(X *p)
```


| Parametre | Açıklama |
| --- | --- |
| X | İşaret edilen tip. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| p | X * | Nesneye ham gösterici. |

### ReturnValue

Nesneye paylaşımlı akıllı işaretçi.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
