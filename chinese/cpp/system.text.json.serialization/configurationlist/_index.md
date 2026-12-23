---
title: "System::Text::Json::Serialization::ConfigurationList 类"
linktitle: "ConfigurationList"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::ConfigurationList 类。"
type: docs
weight: 100
url: /zh/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | 获取指向集合中第一个元素（如果有）的迭代器。 |
| [begin](./begin/)() const | 获取指向集合的 const 限定实例中第一个元素（如果有）的迭代器。 |
| [cbegin](./cbegin/)() const | 获取指向集合中第一个 const 限定元素（如果有）的迭代器。 |
| [cend](./cend/)() const | 获取指向集合中最后一个 const 限定元素（如果有）之后的迭代器。 |
| [Clear](./clear/)() override | 删除集合中的所有元素。 |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | 获取指向集合中最后一个元素（如果有）之后的迭代器。 |
| [end](./end/)() const | 获取指向集合的 const 限定实例中最后一个元素（如果有）之后的迭代器。 |
| [get_Count](./get_count/)() const override | 获取集合中的元素数量。 |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | 检查集合是否为只读。 |
| [GetEnumerator](./getenumerator/)() override | 获取枚举器。 |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | 获取项目在容器中首次出现的索引。 |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | 获取指向集合的 const 限定实例中第一个元素（如果有）的迭代器。 |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | 获取指向集合中第一个元素（如果有）的迭代器。 |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | 获取指向集合的 const 限定实例中最后一个元素（如果有）之后的迭代器。 |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | 获取指向集合中最后一个元素（如果有）之后的迭代器。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [const_iterator](./const_iterator/) | 常量迭代器类型。 |
| [iterator](./iterator/) | 迭代器类型。 |
| [iterator_holder_type](./iterator_holder_type/) | 一种集合类型，其迭代器类型用作当前集合中的迭代器类型。 |
| [virtualized_iterator](./virtualized_iterator/) | 虚拟化类型。 |
| [virtualized_iterator_element](./virtualized_iterator_element/) | 虚拟化元素类型。 |
## 另请参阅

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
