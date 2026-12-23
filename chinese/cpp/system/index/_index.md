---
title: "System::Index 类"
linktitle: "Index"
second_title: "Aspose.Font 适用于 C++"
description: "System::Index 类。表示集合中的索引。该索引可以来自起始位置或末尾。此类型应在栈上分配，并通过值或引用传递给函数。切勿在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 4300
url: /zh/cpp/system/index/
---
## Index class


表示集合中的索引。该索引可以来自起始位置或末尾。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../smartptr/) 类来管理此类型的对象。

```cpp
class Index : public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Equals](./equals/)(const Index\&) const | 确定当前实例和指定的 [Index](./) 是否表示相同的位置。 |
| static [FromEnd](./fromend/)(int32_t) | 创建一个相对于集合末尾的 [Index](./)。 |
| static [get_End](./get_end/)() | 获取一个表示集合末尾的 [Index](./) 对象。 |
| [get_IsFromEnd](./get_isfromend/)() const | 获取一个指示索引是否来自末尾的值。 |
| static [get_Start](./get_start/)() | 获取一个表示集合起始位置的 [Index](./) 对象。 |
| [get_Value](./get_value/)() const | 获取索引值。 |
| [GetHashCode](./gethashcode/)() const | 返回当前索引的哈希码。 |
| [GetOffset](./getoffset/)(int32_t) const | 将当前的 [Index](./) 转换为相对于集合起始位置的偏移量，使用指定的长度。 |
| [Index](./index/)() | 构造一个表示集合起始位置的实例。 |
| [Index](./index/)(int32_t) | 构造一个表示相对于集合起始位置的指定位置的实例。 |
| [Index](./index/)(int32_t, bool) | 构造一个表示指定索引的实例。 |
## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
