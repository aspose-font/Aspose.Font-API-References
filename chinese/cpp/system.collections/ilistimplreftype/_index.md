---
title: "System::Collections::IListImplRefType 类"
linktitle: "IListImplRefType"
second_title: "Aspose.Font 适用于 C++"
description: "System::Collections::IListImplRefType 类。存根实现了 System::Collections::IList 接口，作用于 System::Collections::Generic::List 对象，针对 C++ 中的引用类型的实现。"
type: docs
weight: 1200
url: /zh/cpp/system.collections/ilistimplreftype/
---
## IListImplRefType class


存根实现了 [System::Collections::IList](../ilist/) 接口，作用于 [System::Collections::Generic::List](../../system.collections.generic/list/) 对象，针对引用类型的实现。

```cpp
template<typename T>class IListImplRefType : public virtual System::Collections::IList
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Add](./add/)(SharedPtr\<System::Object\>) override | 将元素添加到列表末尾。 |
| static [BoxValue](./boxvalue/)(System::SharedPtr\<T\>) | 将类型引用转换为对象值。 |
| [Clear](./clear/)() override | 删除所有元素。 |
| [Contains](./contains/)(SharedPtr\<System::Object\>) const override | 检查列表中是否存在该项。 |
| [get_Count](./get_count/)() const override | [ICollection.get_Count()](../icollection/get_count/) 方法实现 获取集合中的元素数量。 |
| [GetEnumerator](./getenumerator/)() override | [IEnumerable.GetEnumerator()](../ienumerable/getenumerator/) 实现 返回一个遍历集合的枚举器。 |
| [idx_get](./idx_get/)(int, int) const override | 获取指定索引处的元素。 |
| [IListImplRefType](./ilistimplreftype/)(System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<T\>\>\>) | 创建新的对象实例。 |
| [IndexOf](./indexof/)(System::SharedPtr\<System::Object\>) const override | 获取项目在容器中首次出现的索引。 |
| [Insert](./insert/)(int, System::SharedPtr\<System::Object\>) override | 在指定位置插入元素，后面的元素向后移动。 |
| [Remove](./remove/)(SharedPtr\<System::Object\>) override | 从列表中移除特定项的第一次出现。 |
| [RemoveAt](./removeat/)(int) override | 移除指定位置的项。 |
| static [UnboxValue](./unboxvalue/)(System::SharedPtr\<System::Object\>) | 将对象值转换为特定类型引用。 |
## 另请参阅

* Class [IList](../ilist/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
