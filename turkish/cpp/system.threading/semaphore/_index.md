---
title: "System::Threading::Semaphore sınıfı"
linktitle: "Semaphore"
second_title: "Aspose.Font C++ için"
description: "System::Threading::Semaphore sınıfı. Semaphore uygulaması. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya operator new kullanarak asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'da fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 1300
url: /tr/cpp/system.threading/semaphore/
---
## Semaphore class


[Semaphore](./) implementation. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class Semaphore : public System::Threading::WaitHandle
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Release](./release/)() | Semafor üzerindeki kilidi serbest bırakır. |
| [Release](./release/)(int) | Semafor üzerindeki birden fazla kilidi serbest bırakır. |
| virtual [Reset](./reset/)() | Semaforu sinyallendirilmemiş duruma ayarlar. Desteklenmez. |
| [Semaphore](./semaphore/)(int, int) | RTTI bilgisi. |
| [Semaphore](./semaphore/)(int, int, const String\&) | Adlandırılmış semafor oluşturur. |
| [Semaphore](./semaphore/)(int, int, const String\&, bool\&) | Adlandırılmış semafor oluşturur. |
| virtual [Set](./set/)() | Semaforu sinyallendirilmiş duruma ayarlar. Desteklenmez. |
| [WaitOne](./waitone/)() override | Semaforu kilitler. Gerekirse sınırsız bekleme yapar. |
| [WaitOne](./waitone/)(int) override | Semaforu kilitler. Gerekirse bekleme yapar. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static [WaitTimeout](../waithandle/waittimeout/) | Fonksiyon tarafından döndürülecek özel değer, aksi takdirde zaman aşımı aşılır ve hiçbir şey sinyal vermezse dizideki sinyallenen nesnenin indeksini döndürür. |
## Ayrıca Bakınız

* Class [WaitHandle](../waithandle/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
