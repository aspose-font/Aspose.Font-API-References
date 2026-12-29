---
title: "System::ComponentModel::BackgroundWorker class"
linktitle: "BackgroundWorker"
second_title: "Aspose.Font C++ için"
description: "System::ComponentModel::BackgroundWorker sınıfı. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da new operatörüyle oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'da fonksiyonlara argüman olarak geçirin."
type: docs
weight: 200
url: /tr/cpp/system.componentmodel/backgroundworker/
---
## BackgroundWorker class


Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da new operatörüyle oluşturmayın, çünkü bu çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin.

```cpp
class BackgroundWorker : public System::ComponentModel::Component
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [BackgroundWorker](./backgroundworker/)() | RTTI bilgisi. |
| [get_WorkerReportsProgress](./get_workerreportsprogress/)() const | [System::ComponentModel::BackgroundWorker](./) ilerleme güncellemelerini raporlayıp raporlayamayacağını gösteren bir değer alır. |
| [ReportProgress](./reportprogress/)(int) | [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) olayını tetikler. |
| [ReportProgress](./reportprogress/)(int, const System::SharedPtr\<System::Object\>\&) | [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) olayını userState nesnesiyle tetikler. |
| [RunWorkerAsync](./runworkerasync/)() | Arka plan işleminin yürütülmesini başlatır. |
| [RunWorkerAsync](./runworkerasync/)(const System::SharedPtr\<System::Object\>\&) | Arka plan işleminin yürütülmesini başlatır. |
| [set_WorkerReportsProgress](./set_workerreportsprogress/)(bool) | [System::ComponentModel::BackgroundWorker](./) ilerleme güncellemelerini raporlayıp raporlayamayacağını gösteren bir değer ayarlar. |
| [~BackgroundWorker](./~backgroundworker/)() | Yıkıcı. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [DoWork](./dowork/) | [System::ComponentModel::BackgroundWorker::RunWorkerAsync](./runworkerasync/) çağrıldığında gerçekleşir. |
| [ProgressChanged](./progresschanged/) | [System::ComponentModel::BackgroundWorker::ReportProgress(int)](./reportprogress/) çağrıldığında gerçekleşir. |
| [RunWorkerCompleted](./runworkercompleted/) | Arka plan işlemi tamamlandığında, iptal edildiğinde veya bir istisna ortaya çıktığında gerçekleşir. |
## Ayrıca Bakınız

* Class [Component](../component/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
