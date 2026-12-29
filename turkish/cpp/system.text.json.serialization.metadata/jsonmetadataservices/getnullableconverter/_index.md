---
title: "System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter metodu"
linktitle: "GetNullableConverter"
second_title: "Aspose.Font C++ için"
description: "C++'ta System::Text::Json::Serialization::Metadata::JsonMetadataServices sınıfının GetNullableConverter metodunu nasıl kullanılır?"
type: docs
weight: 4500
url: /tr/cpp/system.text.json.serialization.metadata/jsonmetadataservices/getnullableconverter/
---
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonSerializerOptions\>) method




```cpp
template<typename T> static std::enable_if<System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonSerializerOptions> options)
```

## Ayrıca Bakınız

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

## Ayrıca Bakınız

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

## Ayrıca Bakınız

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

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonTypeInfo](../../jsontypeinfo/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
