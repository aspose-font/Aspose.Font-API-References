---
title: "clase System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter"
linktitle: "ObjectWithParameterizedConstructorConverter"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::Converters::ObjectWithParameterizedConstructorConverter en C++."
type: docs
weight: 4200
url: /es/cpp/system.text.json.serialization.converters/objectwithparameterizedconstructorconverter/
---
## ObjectWithParameterizedConstructorConverter class




```cpp
template<typename T>class ObjectWithParameterizedConstructorConverter : public System::Text::Json::Serialization::Converters::ObjectDefaultConverter<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_ConstructorIsParameterized](./get_constructorisparameterized/)() override |  |
| [OnTryRead](./ontryread/)(Utf8JsonReader\&, const System::TypeInfo\&, System::SharedPtr\<JsonSerializerOptions\>, ReadStack\&, T\&) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
## Ver también

* Class [ObjectDefaultConverter](../objectdefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Font for C++](../../)
