---
title: "System::Threading::Barrier sınıfı"
linktitle: "Barrier"
second_title: "Aspose.Font C++ için"
description: "System::Threading::Barrier sınıfı. Birden çok iş parçacığının bir aşama sınırında eşzamanlanmasını sağlar. Bu sınıfın nesneleri yalnızca C++'ta System::MakeObject() kullanılarak ayrılmalıdır."
type: docs
weight: 200
url: /tr/cpp/system.threading/barrier/
---
## Barrier class


Birden çok iş parçacığının bir aşama sınırında eşzamanlanmasını sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) kullanılarak ayrılmalıdır.

```cpp
class Barrier : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Mevcut aşamanın numarası (0'dan başlar; .NET 64-bit değer kullanır). |
| [get_ParticipantCount](./get_participantcount/)() const | Her aşama için gereken katılımcı sayısı. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Mevcut aşamaya henüz gelmemiş katılımcılar. |
| [SignalAndWait](./signalandwait/)() | Gelişi işaret eder ve tüm katılımcılar gelene kadar engeller. |
| [SignalAndWait](./signalandwait/)(int) | Gelişi işaret eder ve tümü gelene ya da zaman aşımı dolana kadar engeller. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
