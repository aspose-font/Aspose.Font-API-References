---
title: "System::Text::Json::JsonDocument klass"
linktitle: "JsonDocument"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::JsonDocument klass i C++."
type: docs
weight: 600
url: /sv/cpp/system.text.json/jsondocument/
---
## JsonDocument class




```cpp
class JsonDocument : public System::IDisposable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Dispose](./dispose/)() override | Gör ingenting. |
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
## Se även

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
