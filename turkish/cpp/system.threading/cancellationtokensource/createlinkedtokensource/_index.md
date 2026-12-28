---
title: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource yöntemi"
linktitle: "CreateLinkedTokenSource"
second_title: "Aspose.Font C++ için"
description: "System::Threading::CancellationTokenSource::CreateLinkedTokenSource yöntemi. Sağlanan belirteçlerden herhangi biri iptal edildiğinde iptal olan bağlı bir belirteç kaynağı C++'ta oluşturur."
type: docs
weight: 600
url: /tr/cpp/system.threading/cancellationtokensource/createlinkedtokensource/
---
## CancellationTokenSource::CreateLinkedTokenSource method


Sağlanan belirteçlerden herhangi biri iptal edildiğinde iptal olan bağlı bir belirteç kaynağı oluşturur.

```cpp
static SharedPtr<CancellationTokenSource> System::Threading::CancellationTokenSource::CreateLinkedTokenSource(const CancellationToken &token1, const CancellationToken &token2)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| token1 | const CancellationToken\& | İzlenecek ilk iptal belirteci. |
| token2 | const CancellationToken\& | İzlenecek ikinci iptal belirteci. |

### ReturnValue

Herhangi bir giriş belirteci iptal edildiğinde iptal olacak yeni belirteç kaynağı.
## Açıklamalar



Dönen kaynak, giriş belirtecinden biri zaten iptal edilmişse hemen iptal olur.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [CancellationTokenSource](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
