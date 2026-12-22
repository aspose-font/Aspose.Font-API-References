---
title: "System::ComponentModel::AsyncCompletedEventArgs::AsyncCompletedEventArgs constructor"
linktitle: "AsyncCompletedEventArgs"
second_title: "Aspose.Font لـ C++"
description: "System::ComponentModel::AsyncCompletedEventArgs::AsyncCompletedEventArgs constructor. مُنشئ في C++."
type: docs
weight: 100
url: /ar/cpp/system.componentmodel/asynccompletedeventargs/asynccompletedeventargs/
---
## AsyncCompletedEventArgs::AsyncCompletedEventArgs() constructor


منشئ.

```cpp
System::ComponentModel::AsyncCompletedEventArgs::AsyncCompletedEventArgs()
```

## انظر أيضًا

* Class [AsyncCompletedEventArgs](../)
* Namespace [System::ComponentModel](../../)
* Library [Aspose.Font for C++](../../../)
## AsyncCompletedEventArgs::AsyncCompletedEventArgs(const System::Exception\&, bool, const System::SharedPtr\<System::Object\>\&) constructor


يُنشئ مثيلاً جديداً من الفئة [System.ComponentModel.AsyncCompletedEventArgs](../).

```cpp
System::ComponentModel::AsyncCompletedEventArgs::AsyncCompletedEventArgs(const System::Exception &error, bool canceled, const System::SharedPtr<System::Object> &userState)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| خطأ | const System::Exception\& | أي خطأ حدث أثناء العملية غير المتزامنة. |
| ملغى | bool | قيمة تشير إلى ما إذا تم إلغاء العملية غير المتزامنة. |
| userState | const System::SharedPtr\<System::Object\>\& | كائن الحالة الاختياري المزوّد من قبل المستخدم والذي يُمرَّر إلى طريقة [System.ComponentModel.BackgroundWorker.RunWorkerAsync](../../backgroundworker/runworkerasync/)([System.Object](../../../system/object/)). |

## انظر أيضًا

* Typedef [Exception](../../../system/exception/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [AsyncCompletedEventArgs](../)
* Namespace [System::ComponentModel](../../)
* Library [Aspose.Font for C++](../../../)
