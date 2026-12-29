---
title: "System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter Klasse"
linktitle: "ObjectWithParameterizedConstructorConverter"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter Klasse in C++ verwendet."
type: docs
weight: 4200
url: /de/cpp/system.text.json.serialization.converters/objectwithparameterizedconstructorconverter/
---
## ObjectWithParameterizedConstructorConverter class




```cpp
template<typename T>class ObjectWithParameterizedConstructorConverter : public System::Text::Json::Serialization::Converters::ObjectDefaultConverter<T>
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_ConstructorIsParameterized](./get_constructorisparameterized/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Setzt das n'te Template-Argument auf einen schwachen Zeiger (statt eines geteilten). Ermöglicht das Umschalten von Zeigern in Containern in den schwachen Modus. |
## Siehe auch

* Class [ObjectDefaultConverter](../objectdefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
