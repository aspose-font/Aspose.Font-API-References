---
title: "System::Text::Json::JsonElement::ObjectEnumerator 类"
linktitle: "ObjectEnumerator"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::JsonElement::ObjectEnumerator 类。"
type: docs
weight: 5500
url: /zh/cpp/system.text.json/jsonelement/objectenumerator/
---
## ObjectEnumerator class




```cpp
class ObjectEnumerator : public System::Collections::Generic::IEnumerator<JsonProperty>,
                         public System::Details::BoxableObjectBase
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| [Dispose](./dispose/)() override | 不执行任何操作。 |
| [get_Current](./get_current/)() const override | 获取当前元素。 |
| [GetEnumerator](./getenumerator/)() |  |
| [MoveNext](./movenext/)() override | 将枚举器移动到下一个元素。如果之前未引用任何元素，则将引用设置为第一个可用元素。如果已到达容器末尾，则不执行任何操作。 |
| [ObjectEnumerator](./objectenumerator/)() |  |
| [ObjectEnumerator](./objectenumerator/)(JsonElement, int32_t) |  |
| [Reset](./reset/)() override | 将枚举器重置到第一个元素之前的位置。 |
## 另请参阅

* Class [IEnumerator](../../../system.collections.generic/ienumerator/)
* Class [JsonElement](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
