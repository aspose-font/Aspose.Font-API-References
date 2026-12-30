---
title: "System::Threading::CancellationToken class"
linktitle: "CancellationToken"
second_title: "Aspose.Font C++ için"
description: "System::Threading::CancellationToken sınıfı. İşlemlerin iptal edilmesi gerektiğine dair bildirimi yayar. Bu sınıf, iptal edilmesi gereken bir işlemi bir iş parçacığının diğerlerine bildirmesine olanak tanıyan, iş parçacıkları arasında işbirlikçi iptal mekanizması sağlar. C++'de."
type: docs
weight: 300
url: /tr/cpp/system.threading/cancellationtoken/
---
## CancellationToken class


İşlemlerin iptal edilmesi gerektiğine dair bildirimi yayar. Bu sınıf, iş parçacıkları arasında iş birliğine dayalı iptal mekanizması sağlar; bir iş parçacığının diğerlerine bir işlemin iptal edilmesi gerektiğini bildirmesine olanak tanır.

```cpp
class CancellationToken : public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [CancellationToken](./cancellationtoken/)() | Varsayılan yapıcı. |
| [get_CanBeCanceled](./get_canbecanceled/)() const | Bu tokenin iptal edilmiş durumda olabilme yeteneği olup olmadığını alır. |
| [get_IsCancellationRequested](./get_iscancellationrequested/)() const | Bu token için iptal isteğinin yapılıp yapılmadığını alır. |
| static [get_None](./get_none/)() | Boş bir [System::Threading::CancellationToken](./) değeri döndürür. |
| [Register](./register/)(const Action<>\&) const | İptal istendiğinde çağrılacak bir geri çağırma kaydeder. |
| [ThrowIfCancellationRequested](./throwifcancellationrequested/)() const | İptal istendiğinde bir OperationCanceledException fırlatır. |
## Açıklamalar



[CancellationToken](./) yalnızca ilişkili [CancellationTokenSource](../cancellationtokensource/) aracılığıyla iptal edilebilir.

## Ayrıca Bakınız

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
