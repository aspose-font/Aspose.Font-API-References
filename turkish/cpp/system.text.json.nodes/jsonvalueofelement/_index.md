---
title: "System::Text::Json::Nodes::JsonValueOfElement sınıfı"
linktitle: "JsonValueOfElement"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Nodes::JsonValueOfElement sınıfını nasıl kullanılır."
type: docs
weight: 800
url: /tr/cpp/system.text.json.nodes/jsonvalueofelement/
---
## JsonValueOfElement class




```cpp
class JsonValueOfElement : public System::Text::Json::Nodes::JsonValue<JsonElement>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [DeepCloneCore](./deepclonecore/)() override |  |
| [DeepEqualsCore](./deepequalscore/)(System::SharedPtr\<JsonNode\>) override |  |
| [get_UnderlyingElement](./get_underlyingelement/)() override |  |
| [GetValue](./getvalue/)() |  |
| [JsonValueOfElement](./jsonvalueofelement/)(JsonElement, Nullable\<JsonNodeOptions\>) |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [TryGetValue](./trygetvalue/)(TypeToConvert\&) |  |
| [TryGetValueCore](./trygetvaluecore/)(const System::TypeInfo\&, void *) override | Tip silinmiş erişici, [GetValue<T>()](./getvalue/) tarafından kullanılır; değer düğümleri tarafından geçersiz kılınır. |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<JsonSerializerOptions\>) override |  |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [Value](../jsonvalue/value/) |  |
## Ayrıca Bakınız

* Class [JsonValue](../jsonvalue/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Font for C++](../../)
