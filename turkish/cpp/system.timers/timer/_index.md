---
title: "System::Timers::Timer class"
linktitle: "Timer"
second_title: "Aspose.Font C++ için"
description: "System::Timers::Timer class. C++'ta döngü içinde temsilciyi çağıran zamanlayıcı."
type: docs
weight: 200
url: /tr/cpp/system.timers/timer/
---
## Timer class


[Timer](./) that calls delegate in a loop.

```cpp
class Timer : public System::ComponentModel::Component
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Close](./close/)() | Zamanlayıcıyı durdurur, tahsis edilen kaynakları serbest bırakır. |
| [Dispose](./dispose/)() | Zamanlayıcıyı durdurur, tahsis edilen kaynakları serbest bırakır. |
| [get_AutoReset](./get_autoreset/)() const | Zamanlayıcının otomatik sıfırlama modunda olup olmadığını denetler. |
| [get_Enabled](./get_enabled/)() const | Zamanlayıcının aktif olup olmadığını denetler. |
| [get_Interval](./get_interval/)() const | Zamanlayıcı aralığını alır. |
| [get_IsStopped](./get_isstopped/)() const | Zamanlayıcının durdurulup durdurulmadığını denetler. |
| [set_AutoReset](./set_autoreset/)(bool) | Zamanlayıcıyı otomatik sıfırlama moduna ayarlar veya bu moddan çıkarır. |
| [set_Enabled](./set_enabled/)(bool) | Zamanlayıcıyı başlatır veya durdurur. Zamanlayıcı zaten çalışıyorsa başlatmak zaman sayımını yeniden başlatmaz. |
| [set_Interval](./set_interval/)(double) | Zamanlayıcı aralığını ayarlar. |
| [Start](./start/)() | Zamanlayıcıyı başlatır. Zamanlayıcı zaten çalışıyorsa zaman sayımını yeniden başlatmaz. |
| [Stop](./stop/)() | Zamanlayıcıyı durdurur. |
| [Timer](./timer/)() | RTTI bilgisi. |
| [Timer](./timer/)(double) | Belirtilen aralıkla durdurulmuş zamanlayıcı oluşturur. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [Elapsed](./elapsed/) | Zamanlayıcı tarafından çağrılacak geri arama işlevi. |
## Ayrıca Bakınız

* Class [Component](../../system.componentmodel/component/)
* Namespace [System::Timers](../)
* Library [Aspose.Font for C++](../../)
