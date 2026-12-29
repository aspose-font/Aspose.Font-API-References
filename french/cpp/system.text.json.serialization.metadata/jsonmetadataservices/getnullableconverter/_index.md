---
title: "méthode System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter"
linktitle: "GetNullableConverter"
second_title: "Aspose.Font pour C++"
description: "Comment utiliser la méthode GetNullableConverter de la classe System::Text::Json::Serialization::Metadata::JsonMetadataServices en C++."
type: docs
weight: 4500
url: /fr/cpp/system.text.json.serialization.metadata/jsonmetadataservices/getnullableconverter/
---
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonSerializerOptions\>) method




```cpp
template<typename T> static std::enable_if<System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonSerializerOptions> options)
```

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonSerializerOptions](../../../system.text.json/jsonserializeroptions/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonSerializerOptions\>) method




```cpp
template<typename T> static std::enable_if<!System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonSerializerOptions> options)
```

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonSerializerOptions](../../../system.text.json/jsonserializeroptions/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonTypeInfo\<T\>\>) method




```cpp
template<typename T> static std::enable_if<System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonTypeInfo<T>> underlyingTypeInfo)
```

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonTypeInfo](../../jsontypeinfo/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonTypeInfo\<T\>\>) method




```cpp
template<typename T> static std::enable_if<!System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonTypeInfo<T>> underlyingTypeInfo)
```

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonTypeInfo](../../jsontypeinfo/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
