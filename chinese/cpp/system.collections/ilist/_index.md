---
title: "System::Collections::IList 类"
linktitle: "IList"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::IList 类。IList 表示一个非泛型对象集合，可在 C++ 中通过索引单独访问。"
type: docs
weight: 1100
url: /zh/cpp/system.collections/ilist/
---
## IList class


[IList](./) Represents a non-generic collection of objects that can be individually accessed by index.

```cpp
class IList : public virtual System::Collections::ICollection
```

## 方法

| 方法 | 描述 |
| --- | --- |
| virtual [Add](./add/)(SharedPtr\<System::Object\>) | 将项添加到列表末尾。 |
| virtual [Clear](./clear/)() | 从列表中移除所有项。 |
| virtual [Contains](./contains/)(SharedPtr\<System::Object\>) const | 检查列表中是否存在该项。 |
| virtual [get_IsFixedSize](./get_isfixedsize/)() const | 获取一个值，指示列表是否具有固定大小。 |
| virtual [idx_get](./idx_get/)(int, int) const | RTTI 信息。 |
| virtual [IndexOf](./indexof/)(SharedPtr\<System::Object\>) const | 获取指定项的第一个索引。 |
| virtual [Insert](./insert/)(int, SharedPtr\<System::Object\>) | 在指定索引处将项插入列表。 |
| virtual [Remove](./remove/)(SharedPtr\<System::Object\>) | 从列表中移除指定项的第一次出现。 |
| virtual [RemoveAt](./removeat/)(int) | 从列表中删除指定索引处的项。 |
## 另请参阅

* Class [ICollection](../icollection/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
