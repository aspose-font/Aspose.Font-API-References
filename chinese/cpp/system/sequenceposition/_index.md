---
title: "System::SequencePosition class"
linktitle: "SequencePosition"
second_title: "Aspose.Font 适用于 C++"
description: "System::SequencePosition class. 表示序列中元素的位置。它包装对段对象的引用（通常由 ReadOnlySequence 持有）以及该段中的整数偏移量。此类型应在栈上分配，并通过值或引用传递给函数。绝不要在 C++ 中使用 System::SmartPtr 类来管理此类型的对象。"
type: docs
weight: 6300
url: /zh/cpp/system/sequenceposition/
---
## SequencePosition class


表示序列中元素的位置。它包装对段对象的引用（通常由 ReadOnlySequence 持有）以及该段中的整数偏移量。此类型应在栈上分配，并通过值或引用传递给函数。绝不要使用 [System::SmartPtr](../smartptr/) 类来管理此类型的对象。

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | 确定当前的 [SequencePosition](./) 与指定的是否表示相同的位置。 |
| [GetHashCode](./gethashcode/)() const | 返回当前 [SequencePosition](./) 的哈希码。 |
| [GetInteger](./getinteger/)() const | 获取伴随被引用段的整数偏移量。 |
| [GetObject](./getobject/)() const | 获取此位置指向的段引用。 |
| [SequencePosition](./sequenceposition/)() | 构造一个默认的 [SequencePosition](./)，它不引用任何段。 |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | 构造一个 [SequencePosition](./)，用于标识指定的段引用。 |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | 构造一个 [SequencePosition](./)，用于标识指定的段引用以及该段内的整数偏移量。 |
## 另请参阅

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
