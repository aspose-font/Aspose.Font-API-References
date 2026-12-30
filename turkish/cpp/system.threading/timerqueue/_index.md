---
title: "System::Threading::TimerQueue class"
linktitle: "TimerQueue"
second_title: "Aspose.Font C++ için"
description: "System::Threading::TimerQueue sınıfı. Timer nesnelerini yöneten kuyruk. Bu sadece bir uygulamadır. Timer nesneleri kendileri oraya kaydolur, onları kullanmak için bunu yapmanız gerekmez - bunun yerine Timer sınıfı API'sini kullanın. Bu, erişim işlev(ler)iyle bellek yönetimi yapılan tekil (singleton) bir türdür. C++'da doğrudan onun örneklerini oluşturmayınız."
type: docs
weight: 1900
url: /tr/cpp/system.threading/timerqueue/
---
## TimerQueue class


Timer nesnelerini yöneten kuyruk. Bu sadece bir uygulamadır. [Timer](../timer/) nesneleri kendileri oraya kaydolur, onları kullanmak için bunu yapmanız gerekmez - bunun yerine [Timer](../timer/) sınıfı API'sini kullanın. Bu, erişim işlev(ler)iyle bellek yönetimi yapılan tekil bir türdür. Doğrudan onun örneklerini oluşturmayınız.

```cpp
class TimerQueue
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Add](./add/)(Timer *) | Zamanlayıcıyı kuyruğa kaydeder. |
| [Delete](./delete/)(Timer *) | Zamanlayıcıyı kuyruktan siler. |
| static [GetInstance](./getinstance/)() | Uygulama singleton. |
| static [JoinWorkerThread](./joinworkerthread/)() | İşçi iş parçacığına katılır. Gerekirse sonsuz bekler. |
| [operator=](./operator=/)(const TimerQueue\&) | Kopyalama yok. |
| [TimerQueue](./timerqueue/)(const TimerQueue\&) | Kopyalama yok. |
## Ayrıca Bakınız

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
