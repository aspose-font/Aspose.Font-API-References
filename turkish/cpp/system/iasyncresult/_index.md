---
title: "System::IAsyncResult sınıfı"
linktitle: "IAsyncResult"
second_title: "Aspose.Font C++ için"
description: "System::IAsyncResult sınıfı. Asenkron işlemin durumunu temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'ta fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 3400
url: /tr/cpp/system/iasyncresult/
---
## IAsyncResult class


Asenkron işlemin durumunu temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak ayrılmalıdır. Bu türün örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına neden olur. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class IAsyncResult : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [get_AsyncState](./get_asyncstate/)() | Asenkron işlem hakkında bilgileri içeren bir nesne döndürür. |
| virtual [get_AsyncWaitHandle](./get_asyncwaithandle/)() | Asenkron işlemin tamamlanmasını beklemek için kullanılabilecek bir WaitHandle örneği döndürür. |
| virtual [get_CompletedSynchronously](./get_completedsynchronously/)() | Asenkron işlemin senkron olarak tamamlanıp tamamlanmadığını gösteren bir değer döndürür. |
| virtual [get_IsCompleted](./get_iscompleted/)() | Asenkron işlemin tamamlanıp tamamlanmadığını gösteren bir değer döndürür. |
| virtual [~IAsyncResult](./~iasyncresult/)() | Yıkıcı. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [smart_ptr](./smart_ptr/) | [IAsyncResult](./) için paylaşımlı işaretçi. |
## Ayrıca Bakınız

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
