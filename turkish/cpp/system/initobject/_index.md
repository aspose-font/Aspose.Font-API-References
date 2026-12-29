---
title: "System::InitObject yöntemi"
linktitle: "NesneyiBaşlat"
second_title: "Aspose.Font C++ için"
description: "System::InitObject yöntemi. C++'ta paylaşımlı sahiplikle bir nesnenin başlatılmasını gerçekleştirir."
type: docs
weight: 23600
url: /tr/cpp/system/initobject/
---
## System::InitObject method


Paylaşımlı sahiplikle bir nesnenin başlatılmasını gerçekleştirir.

```cpp
template<typename T> Details::ObjectBuilder<T, SharedPtr<T>> System::InitObject(const SharedPtr<T> &object)
```


| Parametre | Açıklama |
| --- | --- |
| T | Başlatılacak nesnenin türü |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| object | const SharedPtr\<T\>\& | [Object](../object/) başlatılacak |

### ReturnValue

Paylaşımlı gösterici oluşturmak için yapılandırılmış ObjectBuilder
## Açıklamalar



[Object](../object/) initialization must be finished with [Get()](../get/) call 

## Ayrıca Bakınız

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
