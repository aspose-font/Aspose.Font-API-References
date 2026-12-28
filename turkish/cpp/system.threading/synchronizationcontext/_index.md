---
title: "System::Threading::SynchronizationContext sınıfı"
linktitle: "SynchronizationContext"
second_title: "Aspose.Font C++ için"
description: "System::Threading::SynchronizationContext sınıfı. C++'da çeşitli senkronizasyon işlemleri arasında bir senkronizasyon bağlamını yaymak için temel işlevselliği sağlar."
type: docs
weight: 1400
url: /tr/cpp/system.threading/synchronizationcontext/
---
## SynchronizationContext class


Farklı senkronizasyon işlemleri arasında bir senkronizasyon bağlamını yaymak için temel işlevselliği sağlar.

```cpp
class SynchronizationContext : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [get_Current](./get_current/)() | Mevcut iş parçacığı için senkronizasyon bağlamını alır. |
| virtual [Post](./post/)(SendOrPostCallback, SharedPtr\<Object\>) | Geri çağırmayı asenkron olarak çalıştırır. |
| virtual [Send](./send/)(SendOrPostCallback, SharedPtr\<Object\>) | Geri çağırmayı senkron olarak çalıştırır. |
| static [SetSynchronizationContext](./setsynchronizationcontext/)(const SharedPtr\<SynchronizationContext\>\&) | Mevcut iş parçacığı için senkronizasyon bağlamını ayarlar. |
| [SynchronizationContext](./synchronizationcontext/)() | RTTI bilgisi. |
## Açıklamalar


Bu sınıf, iş parçacıkları arasında senkronizasyon bağlamının yayılmasını sağlar ve geri çağırmaları veya çağrıları uygun iş parçacığına veya senkronizasyon bağlamına yönlendirmek için kullanılır.
Sahte uygulama.

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
