---
title: "System::Threading::CountdownEvent sınıfı"
linktitle: "CountdownEvent"
second_title: "Aspose.Font C++ için"
description: "System::Threading::CountdownEvent sınıfı. Sayacı sıfıra ulaşana kadar bekleyicileri engeller. Bu sınıfın nesneleri yalnızca C++'da System::MakeObject() kullanılarak ayrılmalıdır."
type: docs
weight: 600
url: /tr/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Sayacı sıfıra ulaşana kadar bekleyicileri engeller. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) kullanılarak ayrılmalıdır.

```cpp
class CountdownEvent : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AddCount](./addcount/)() | Sayacı artırır; sayaç sıfır iken izin verilmez. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Mevcut sayaç. |
| [get_InitialCount](./get_initialcount/)() const | Oluşturulurken sağlanan başlangıç sayacı. |
| [get_IsSet](./get_isset/)() const | Sayaç sıfır ise doğru. |
| [Reset](./reset/)() | Sayacı initialCount değerine sıfırlar. Bekleyiciler mevcutken izin verilmez. |
| [Signal](./signal/)() | Sayacı azaltır; 0'a ulaştığında iç olayı ayarlar. Zaten sıfır ise System::InvalidOperationException fırlatır. |
| [SignalAndCheck](./signalandcheck/)() | Sinyal verir ve sayım sıfıra düşerse true döndürür. |
| [Wait](./wait/)(int) | Sayım sıfıra ulaşana veya zaman aşımı dolana kadar engeller. |
| [Wait](./wait/)() | Sayım sıfıra ulaşana kadar süresiz olarak engeller. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
