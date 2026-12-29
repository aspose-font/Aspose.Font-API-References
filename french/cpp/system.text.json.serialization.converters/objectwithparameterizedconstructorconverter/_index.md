---
title: "System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter classe"
linktitle: "ObjectWithParameterizedConstructorConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la classe System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter en C++."
type: docs
weight: 4200
url: /fr/cpp/system.text.json.serialization.converters/objectwithparameterizedconstructorconverter/
---
## ObjectWithParameterizedConstructorConverter class




```cpp
template<typename T>class ObjectWithParameterizedConstructorConverter : public System::Text::Json::Serialization::Converters::ObjectDefaultConverter<T>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_ConstructorIsParameterized](./get_constructorisparameterized/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Définir le n-ième argument de modèle comme un pointeur faible (plutôt que partagé). Permet de basculer les pointeurs dans les conteneurs en mode faible. |
## Voir aussi

* Class [ObjectDefaultConverter](../objectdefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
