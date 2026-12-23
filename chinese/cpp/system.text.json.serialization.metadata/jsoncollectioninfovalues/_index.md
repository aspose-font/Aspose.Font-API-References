---
title: "System::Text::Json::Serialization::Metadata::JsonCollectionInfoValues 类"
linktitle: "JsonCollectionInfoValues"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::Serialization::Metadata::JsonCollectionInfoValues 类。"
type: docs
weight: 400
url: /zh/cpp/system.text.json.serialization.metadata/jsoncollectioninfovalues/
---
## JsonCollectionInfoValues class




```cpp
template<typename TCollection>class JsonCollectionInfoValues : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_ElementInfo](./get_elementinfo/)() |  |
| [get_FastObjectCreator](./get_fastobjectcreator/)() const |  |
| [get_FastSerializeContext](./get_fastserializecontext/)() const |  |
| [get_FastSerializeHandler](./get_fastserializehandler/)() const |  |
| [get_KeyInfo](./get_keyinfo/)() |  |
| [get_NumberHandling](./get_numberhandling/)() |  |
| [get_ObjectCreator](./get_objectcreator/)() |  |
| [get_PolymorphismOptions](./get_polymorphismoptions/)() |  |
| [get_SerializeHandler](./get_serializehandler/)() |  |
| [get_TypeClassifierFactory](./get_typeclassifierfactory/)() |  |
| [init_ElementInfo](./init_elementinfo/)(System::SharedPtr\<JsonTypeInfoBase\>) |  |
| [init_KeyInfo](./init_keyinfo/)(System::SharedPtr\<JsonTypeInfoBase\>) |  |
| [init_NumberHandling](./init_numberhandling/)(JsonNumberHandling) |  |
| [init_ObjectCreator](./init_objectcreator/)(Func\<TCollection\>) |  |
| [init_ObjectCreatorFast](./init_objectcreatorfast/)(ObjectCreatorFn) |  |
| [init_PolymorphismOptions](./init_polymorphismoptions/)(System::SharedPtr\<JsonPolymorphismOptions\>) |  |
| [init_SerializeHandler](./init_serializehandler/)(Action\<System::SharedPtr\<Utf8JsonWriter\>, TCollection\>) |  |
| [init_SerializeHandlerFast](./init_serializehandlerfast/)(SerializeHandlerFn, void *) |  |
| [init_TypeClassifierFactory](./init_typeclassifierfactory/)(System::SharedPtr\<JsonTypeClassifierFactoryBase\>) |  |
| [JsonCollectionInfoValues](./jsoncollectioninfovalues/)() |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | 将第 n 个模板参数设置为弱指针（而不是共享指针）。允许在容器中将指针切换为弱模式。 |
## Typedefs

| 类型定义 | 描述 |
| --- | --- |
| [ObjectCreatorFn](./objectcreatorfn/) |  |
| [SerializeHandlerFn](./serializehandlerfn/) |  |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
