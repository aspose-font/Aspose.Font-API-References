---
title: "System::Collections::Generic::IReadOnlyDictionary 类"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::Generic::IReadOnlyDictionary 类。只读字典类容器的接口。此类的对象只能使用 System::MakeObject() 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 System::SmartPtr 指针中，并在 C++ 中使用该指针将其作为参数传递给函数。"
type: docs
weight: 2900
url: /zh/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


只读字典类容器的接口。此类的对象只能使用 [System::MakeObject()](../../system/makeobject/) 函数分配。切勿在栈上或使用 operator new 创建此类型的实例，因为这会导致运行时错误和/或断言故障。始终将此类包装在 [System::SmartPtr](../../system/smartptr/) 指针中，并使用该指针将其作为参数传递给函数。

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| 参数 | 描述 |
| --- | --- |
| TKey | 密钥类型。 |
| TValue | 值类型。 |
## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | RTTI 信息。 |
| virtual [idx_get](./idx_get/)(const TKey\&) const | 获取函数。 |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | 查找值并在找到时检索它。 |

## 另请参阅

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
