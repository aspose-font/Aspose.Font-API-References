---
title: "System::BuildObject method"
linktitle: "BuildObject"
second_title: "Aspose.Font C++ için"
description: "System::BuildObject yöntemi. C++'ta paylaşımlı sahiplikle bir nesne oluşturun."
type: docs
weight: 16600
url: /tr/cpp/system/buildobject/
---
## System::BuildObject method


Paylaşımlı sahiplikle bir nesne oluşturun.

```cpp
template<typename T,typename...> Details::ObjectBuilder<T, SharedPtr<T>> System::BuildObject(Args &&... args)
```


| Parametre | Açıklama |
| --- | --- |
| T | Oluşturulacak nesnenin türü |
| Argümanlar | Nesne oluşturma için argüman türleri |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| args | Args\&&... | Nesne yapıcıya iletilecek argümanlar |

### ReturnValue

Paylaşımlı gösterici oluşturmak için yapılandırılmış ObjectBuilder
## Açıklamalar



Bir [SharedPtr<T>](../sharedptr/) oluşturur ve onun için bir oluşturucu döndürür
[Object](../object/) construction must be finished with [Get()](../get/) call 

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
