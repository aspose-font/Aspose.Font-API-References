---
title: "System::Buffers ad alanı"
linktitle: "System::Buffers"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Buffers ad alanını nasıl kullanılır."
type: docs
weight: 2800
url: /tr/cpp/system.buffers/
---



## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Verilerin yazılabileceği yığın tabanlı, dizi destekli bir çıktı alıcısını temsil eder. |
| [ArrayPool](./arraypool/) | Yönetilen dizi örneklerini yeniden kullanmak için iş parçacığı güvenli bir havuz sağlar ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Arabelleklerle çalışmak için uzantı tarzı yardımcı yöntemler sağlar. |
| [IBufferWriter](./ibufferwriter/) | Veri için bir alıcıyı temsil eder; tüketici bu alıcıya veri yazabilir. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new kullanarak oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../system/smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [MemoryHandle](./memoryhandle/) | Bellek bloğuna bir tutamağı temsil eder. |
| [MemoryManager](./memorymanager/) | Bellek bloklarını yönetmek için bir soyutlama sağlar. |
| [ReadOnlySequence](./readonlysequence/) | Tek bir bitişik bellek bloğu ya da bitişik bellek segmentlerinden oluşan bir bağlı liste tarafından desteklenebilen bir öğe dizisini temsil eder. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Çok segmentli bir [ReadOnlySequence<T>](./readonlysequence/) içinde yer alan tek bir bitişik bellek segmentini tutan bir bağlı‑liste düğümünü temsil eder. |
| [SearchValues](./searchvalues/) | Verimli arama için optimize edilmiş, değiştirilemez, yalnızca okunabilir bir değer kümesi sağlar. Değerler bir hash kümesinde depolanır, bu yüzden [Contains()](./searchvalues/contains/) ortalama O(1) bir arama yapar. |
| [StandardFormat](./standardformat/) | İsteğe bağlı bir hassasiyete sahip standart bir biçim belirteçini temsil eder. Bir biçim simgesini (tek bir karakter, ör. 'D', 'X', 'O' veya varsayılan biçim için '\\0') ve [0, 99] aralığında isteğe bağlı bir hassasiyeti kapsar. Bu tip yığına (stack) ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için asla [System::SmartPtr](../system/smartptr/) sınıfını kullanmayın. |
## Enums

| Enum | Açıklama |
| --- | --- |
| [OperationStatus](./operationstatus/) | Bir tamponu işleyen bir işlemin durumunu temsil eder. |
