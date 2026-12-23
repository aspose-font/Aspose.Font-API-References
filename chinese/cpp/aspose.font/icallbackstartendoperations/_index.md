---
title: "Aspose::Font::ICallbackStartEndOperations 类"
linktitle: "ICallbackStartEndOperations"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::ICallbackStartEndOperations 类。旨在用于需要在方法开始前和结束后执行某些逻辑的场景。StartCallbackOperation(ICallbackOperationParams) 和 EndCallbackOperation(ICallbackOperationParams) 的参数需要由在 C++ 中继承 ICallbackOperationParams 接口的类来定义。"
type: docs
weight: 1000
url: /zh/cpp/aspose.font/icallbackstartendoperations/
---
## ICallbackStartEndOperations class


旨在用于需要在方法开始前和结束后执行某些逻辑的场景。需要由类来定义 [StartCallbackOperation(ICallbackOperationParams)](../) 和 [EndCallbackOperation(ICallbackOperationParams)](../) 的参数，这些类必须继承 [ICallbackOperationParams](../icallbackoperationparams/) 接口。

```cpp
class ICallbackStartEndOperations : public virtual System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [EndCallbackOperation](./endcallbackoperation/)(const System::SharedPtr\<ICallbackOperationParams\>\&) |  |
| virtual [StartCallbackOperation](./startcallbackoperation/)(const System::SharedPtr\<ICallbackOperationParams\>\&) |  |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
