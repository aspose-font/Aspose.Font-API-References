---
title: "System::Threading::CancellationTokenRegistration class"
linktitle: "CancellationTokenRegistration"
second_title: "Aspose.Font C++ için"
description: "System::Threading::CancellationTokenRegistration sınıfı. C++'da bir iptal belirteci geri çağırması için kaydı temsil eder."
type: docs
weight: 400
url: /tr/cpp/system.threading/cancellationtokenregistration/
---
## CancellationTokenRegistration class


İptal belirteci geri çağrısı için bir kaydı temsil eder.

```cpp
class CancellationTokenRegistration
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Dispose](./dispose/)() | Kayıtı iptal eder ve geri çağırmayı ilişkili [CancellationTokenSource](../cancellationtokensource/) üzerinden kaldırır. Bu yöntemi çağırdıktan sonra, ilişkili [CancellationTokenSource](../cancellationtokensource/) iptal edildiğinde kayıtlı geri çağırma artık tetiklenmez. |
## Açıklamalar


Bu sınıf, bir iptal belirtecinden geri çağırmanın kaydını kaldırmaya izin verir. İptal edildiğinde, geri çağırmayı ilişkili [CancellationTokenSource](../cancellationtokensource/) üzerinden kaldırır.
Bu sınıf doğrudan oluşturulmamalıdır - [CancellationToken](../cancellationtoken/) kayıt yöntemleri tarafından döndürülür.

## Ayrıca Bakınız

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
