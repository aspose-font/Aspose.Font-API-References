---
title: "System::Text::Json::Nodes::JsonValueOfElement فئة"
linktitle: "JsonValueOfElement"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام System::Text::Json::Nodes::JsonValueOfElement فئة في C++."
type: docs
weight: 800
url: /ar/cpp/system.text.json.nodes/jsonvalueofelement/
---
## JsonValueOfElement class




```cpp
class JsonValueOfElement : public System::Text::Json::Nodes::JsonValue<JsonElement>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [DeepEqualsCore](./deepequalscore/)(System::SharedPtr\<JsonNode\>) override |  |
| [get_UnderlyingElement](./get_underlyingelement/)() override |  |
| [GetValue](./getvalue/)() |  |
| [JsonValueOfElement](./jsonvalueofelement/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
| [TryGetValue](./trygetvalue/)(TypeToConvert\&) |  |
| [TryGetValueCore](./trygetvaluecore/)(const System::TypeInfo\&, void *) override | الوصول المُمحى النوع المستخدم بواسطة [GetValue<T>()](./getvalue/); تم تجاوزها بواسطة عقد القيم. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## الحقول

| حقل | الوصف |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## انظر أيضًا

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
