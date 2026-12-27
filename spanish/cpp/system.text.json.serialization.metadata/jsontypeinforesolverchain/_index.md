---
title: "Clase System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain"
linktitle: "JsonTypeInfoResolverChain"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Metadata::JsonTypeInfoResolverChain en C++."
type: docs
weight: 1800
url: /es/cpp/system.text.json.serialization.metadata/jsontypeinforesolverchain/
---
## JsonTypeInfoResolverChain class




```cpp
class JsonTypeInfoResolverChain : public System::Text::Json::Serialization::ConfigurationList<System::SharedPtr<IJsonTypeInfoResolver>>,
                                  public System::Text::Json::Serialization::Metadata::IJsonTypeInfoResolver,
                                  public System::Text::Json::Serialization::Metadata::IBuiltInJsonTypeInfoResolver
```

## Métodos

| Método | Descripción |
| --- | --- |
| [AddFlattened](./addflattened/)(System::SharedPtr\<IJsonTypeInfoResolver\>) |  |
| [get_IsReadOnly](./get_isreadonly/)() const override | Comprueba si la colección es de solo lectura. |
| [GetTypeInfo](./gettypeinfo/)(const TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>) override |  |
| [JsonTypeInfoResolverChain](./jsontypeinforesolverchain/)() |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [ToString](./tostring/)() const override | Análogo del método C# [Object.ToString()](../../system/object/tostring/). Permite convertir objetos personalizados a cadena. |
## Ver también

* Class [ConfigurationList](../../system.text.json.serialization/configurationlist/)
* Class [IJsonTypeInfoResolver](../ijsontypeinforesolver/)
* Class [IBuiltInJsonTypeInfoResolver](../ibuiltinjsontypeinforesolver/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Font for C++](../../)
