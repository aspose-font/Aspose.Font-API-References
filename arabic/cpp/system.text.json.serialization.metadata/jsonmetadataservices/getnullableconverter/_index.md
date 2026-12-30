---
title: "طريقة System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter"
linktitle: "GetNullableConverter"
second_title: "Aspose.Font لـ C++"
description: "كيفية استخدام طريقة GetNullableConverter من الفئة System::Text::Json::Serialization::Metadata::JsonMetadataServices في C++."
type: docs
weight: 4500
url: /ar/cpp/system.text.json.serialization.metadata/jsonmetadataservices/getnullableconverter/
---
## JsonMetadataServices::GetNullableConverter(System::SharedPtr\<JsonSerializerOptions\>) method




```cpp
template<typename T> static std::enable_if<System::Constraints::IsCsPointer<T>::value, System::SharedPtr<JsonConverter<Nullable<T>>>>::type System::Text::Json::Serialization::Metadata::JsonMetadataServices::GetNullableConverter(System::SharedPtr<JsonSerializerOptions> options)
```

## انظر أيضًا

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

## انظر أيضًا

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

## انظر أيضًا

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

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonConverter](../../../system.text.json.serialization/jsonconverter/)
* Class [Nullable](../../../system/nullable/)
* Class [JsonTypeInfo](../../jsontypeinfo/)
* Class [JsonMetadataServices](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Font for C++](../../../)
