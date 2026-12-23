---
title: "System::EventHandler typedef"
linktitle: "EventHandler"
second_title: "Aspose.Font 适用于 C++"
description: "System::EventHandler typedef。表示对事件作出响应并处理的函数。此类型应在栈上分配，并通过值或引用传递给函数。切勿在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 12700
url: /zh/cpp/system/eventhandler/
---
## EventHandler typedef


表示对事件作出响应并处理的函数。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../smartptr/) 类来管理此类型的对象。

```cpp
using System::EventHandler = MulticastDelegate<void(System::SharedPtr<Object>, TEventArgs)>
```


## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
