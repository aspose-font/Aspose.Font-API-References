---
title: "System::Range 类"
linktitle: "范围"
second_title: "Aspose.Font 适用于 C++"
description: "System::Range 类。表示具有起始和结束索引的范围。此类型应在栈上分配，并通过值或引用传递给函数。切勿在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 5900
url: /zh/cpp/system/range/
---
## Range class


表示具有起始和结束索引的范围。此类型应在栈上分配，并通过值或引用传递给函数。切勿使用 [System::SmartPtr](../smartptr/) 类来管理此类型的对象。

```cpp
class Range : public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| static [EndAt](./endat/)(const Index\&) | 创建一个范围，从集合的起始位置开始，结束于指定的结束索引。 |
| [Equals](./equals/)(const Range\&) const | 确定当前范围是否等于指定的范围。 |
| static [get_All](./get_all/)() | 返回一个表示整个集合的 [Range](./)。 |
| [get_End](./get_end/)() const | 获取结束索引。 |
| [get_Start](./get_start/)() const | 获取起始索引。 |
| [GetHashCode](./gethashcode/)() const | 返回当前范围的哈希码。 |
| [GetOffsetAndLength](./getoffsetandlength/)(int32_t) const | 计算指定集合长度的零基起始偏移量和长度。 |
| [Range](./range/)() | 构造一个空范围。 |
| [Range](./range/)(const Index\&, const Index\&) | 从指定的起始和结束索引构造一个 [Range](./)。 |
| static [StartAt](./startat/)(const Index\&) | 创建一个范围，从指定的起始索引开始，延伸至集合的结束。 |
## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
