---
title: "System::Text::Json::JsonDocument 类"
linktitle: "JsonDocument"
second_title: "Aspose.Font 适用于 C++"
description: "如何在 C++ 中使用 System::Text::Json::JsonDocument 类。"
type: docs
weight: 600
url: /zh/cpp/system.text.json/jsondocument/
---
## JsonDocument class




```cpp
class JsonDocument : public System::IDisposable
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [Dispose](./dispose/)() override | 不执行任何操作。 |
| [get_RootElement](./get_rootelement/)() |  |
| static [Parse](./parse/)(ReadOnlyMemory\<uint8_t\>, JsonDocumentOptions) |  |
| static [Parse](./parse/)(Buffers::ReadOnlySequence\<uint8_t\>, JsonDocumentOptions) |  |
| static [Parse](./parse/)(System::SharedPtr\<IO::Stream\>, JsonDocumentOptions) |  |
| static [Parse](./parse/)(ReadOnlyMemory\<char16_t\>, JsonDocumentOptions) |  |
| static [Parse](./parse/)(String, JsonDocumentOptions) |  |
| static [ParseValue](./parsevalue/)(Utf8JsonReader\&) |  |
| static [TryParseValue](./tryparsevalue/)(Utf8JsonReader\&, System::SharedPtr\<JsonDocument\>\&) |  |
| [WriteTo](./writeto/)(System::SharedPtr\<Utf8JsonWriter\>) |  |
| virtual [~JsonDocument](./~jsondocument/)() |  |
## 另请参阅

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
