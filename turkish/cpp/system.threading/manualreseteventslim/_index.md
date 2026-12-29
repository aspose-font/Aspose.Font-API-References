---
title: "System::Threading::ManualResetEventSlim sınıfı"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font C++ için"
description: "System::Threading::ManualResetEventSlim sınıfı. Çekirdek beklemeye geri dönmeden önce kısa bir süre dönen hafif bir manuel sıfırlama olayı. Bu sınıfın nesneleri yalnızca System::MakeObject() kullanılarak ayrılmalıdır. C++'ta yığıt (stack) üzerinde veya operator new ile örnek oluşturmayın."
type: docs
weight: 1000
url: /tr/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Kernelle beklemeye geri dönmeden önce kısa bir süre dönen hafif bir manuel sıfırlama olayı. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) kullanılarak ayrılmalıdır. Yığıt üzerinde veya operator new aracılığıyla örnek oluşturmayın.

```cpp
class ManualResetEventSlim : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Şu anda sinyal verilmişse true. |
| [get_SpinCount](./get_spincount/)() const | Kernelle beklemeye geri dönmeden önce kullanılan döndürme sayısı. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Varsayılan yapıcı: başlangıçta sinyal verilmemiş, varsayılan döndürme sayısı. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Durumu sinyal verilmemiş olarak sıfırlar. |
| [Set](./set/)() | Durumu sinyal verilmiş olarak ayarlar ve tüm bekleyeni serbest bırakır. |
| [Wait](./wait/)(int) | Sinyal verilene veya zaman aşımına kadar engeller. |
| [Wait](./wait/)() | Sinyal verilene kadar süresiz olarak engeller. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
