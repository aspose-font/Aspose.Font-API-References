---
title: "System::Diagnostics::TraceListenerCollection sınıfı"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font C++ için"
description: "System::Diagnostics::TraceListenerCollection sınıfı. TraceListener nesnelerinin bir listesini sağlar. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisiyle sarmalayın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 900
url: /tr/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Bu, [TraceListener](../tracelistener/) nesnelerinin bir listesini sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../../system/makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tür bir örneği yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../../system/smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Dinleyiciyi listenin sonuna ekler. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Dinleyiciler dizisini listenin sonuna ekler. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Başka bir dinleyici koleksiyonunun içeriğini listenin sonuna ekler. |
| [AddRange](./addrange/)(IEnumerablePtr) | RTTI verileri. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Dinleyiciyi belirtilen konuma ayarlar. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Dinleyiciyi belirtilen konuma ekler. |
| [TraceListenerCollection](./tracelistenercollection/)() | Boş bir koleksiyon oluşturur. |
## Ayrıca Bakınız

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
