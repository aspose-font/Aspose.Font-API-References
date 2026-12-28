---
title: "System::Threading ad alanı"
linktitle: "System::Threading"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Threading ad alanını nasıl kullanılır."
type: docs
weight: 8100
url: /tr/cpp/system.threading/
---



## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [AutoResetEvent](./autoresetevent/) | [Event](../system/event/) otomatik olarak sıfırlanan bekleyen iş parçacığını bildirmek için. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek hiçbir zaman yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Barrier](./barrier/) | Bir faz sınırında birden çok iş parçacığının senkronize olmasını sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) kullanılarak ayrılmalıdır. |
| [CancellationToken](./cancellationtoken/) | İşlemlerin iptal edilmesi gerektiğine dair bildirimi yayar. Bu sınıf, iş parçacıkları arasında iş birliğine dayalı iptal mekanizması sağlar; bir iş parçacığının diğerlerine bir işlemin iptal edilmesi gerektiğini bildirmesine olanak tanır. |
| [CancellationTokenRegistration](./cancellationtokenregistration/) | İptal belirteci geri çağrısı için bir kaydı temsil eder. |
| [CancellationTokenSource](./cancellationtokensource/) | İptal bildirimlerini tetiklemek için kullanılabilen bir iptal belirteci kaynağı. |
| [CountdownEvent](./countdownevent/) | Sayısı sıfıra ulaşana kadar bekleyenleri engeller. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) kullanılarak ayrılmalıdır. |
| [EventWaitHandle](./eventwaithandle/) | [Event](../system/event/) bekleyen iş parçacığına gönderilebilen. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek hiçbir zaman yığına (stack) ya da operator new ile oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Interlocked](./interlocked/) | İş parçacığı güvenli işlemler için API sağlar. Bu, örnek hizmeti olmayan statik bir türdür. Onun hiçbir şekilde örneklerini oluşturmayın. |
| [ManualResetEvent](./manualresetevent/) | [Event](../system/event/) bekleyen iş parçacığını otomatik olarak sıfırlamayan bir şekilde bildirmek için. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek, yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ManualResetEventSlim](./manualreseteventslim/) | Çekirdek beklemeye geri dönmeden önce kısa bir süre dönen hafif bir manuel sıfırlama olayı. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) kullanılarak ayrılmalıdır. Yığıt üzerinde veya operator new aracılığıyla örnek oluşturulmamalıdır. |
| [Monitor](./monitor/) | Sınıf [Monitor](./monitor/) nesnelere erişimi senkronize eden bir mekanizma sağlar. |
| [Mutex](./mutex/) | [Mutex](./mutex/) uygulaması. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Semaphore](./semaphore/) | [Semaphore](./semaphore/) uygulaması. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [SynchronizationContext](./synchronizationcontext/) | Farklı senkronizasyon işlemleri arasında bir senkronizasyon bağlamını yaymak için temel işlevselliği sağlar. |
| [Thread](./thread/) | [Thread](./thread/) uygulaması. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ThreadPool](./threadpool/) | [Thread](./thread/) havuz API'si, işleri bir kuyruğa iterek çalışan iş parçacığı havuzu tarafından okunmasını sağlar. Bu, örnek hizmeti olmayan statik bir türdür. Onun örneklerini hiçbir şekilde oluşturmamalısınız. |
| [ThreadPoolImpl](./threadpoolimpl/) | [Thread](./thread/) havuz iç veri. Bu, bellek yönetimi erişim işlev(ler)iyle yapılan bir tek örnek (singleton) türdür. Onun örneklerini doğrudan oluşturulmamalıdır. |
| [Timer](./timer/) | [Timer](./timer/) sınıfı, gecikmeden sonra işi ayrı bir iş parçacığında yürütür. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [TimerQueue](./timerqueue/) | [Timer](./timer/) nesnelerini yöneten kuyruk. Bu sadece bir uygulamadır. [Timer](./timer/) nesneleri kendileri burada kaydolur, onları kullanmak için bunu yapmanıza gerek yoktur - bunun yerine [Timer](./timer/) sınıfı API'sini kullanın. Bu, bellek yönetimi erişim işlev(ler)iyle yapılan bir tek örnek (singleton) türdür. Onun örneklerini doğrudan oluşturulmamalıdır. |
| [WaitHandle](./waithandle/) | Bekleme ilkel taban sınıfı. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örnek yığıt üzerinde veya operator new kullanılarak oluşturulmamalıdır, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
## Enums

| Enum | Açıklama |
| --- | --- |
| [ApartmentState](./apartmentstate/) | İş parçacığının apartment durumunu ayarlar. |
| [EventResetMode](./eventresetmode/) | Olay durumunun nasıl sıfırlandığını gösterir. |
| [ThreadState](./threadstate/) | İş parçacığının durumu. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [ParameterizedThreadStart](./parameterizedthreadstart/) | Tek parametreli [Thread](./thread/) işlevi. |
| [SendOrPostCallback](./sendorpostcallback/) |  |
| [ThreadStart](./threadstart/) | Parametresiz [Thread](./thread/) işlevi. |
| [TimerCallback](./timercallback/) | Zamanlayıcı tarafından çağrılacak geri arama işlevi. |
| [wait_handle_t](./wait_handle_t/) | Handle türü. |
| [WaitCallback](./waitcallback/) | Bir yer olduğunda yürütülecek geri arama öğesi. |
