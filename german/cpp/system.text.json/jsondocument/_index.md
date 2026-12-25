---
title: "System::Text::Json::JsonDocument Klasse"
linktitle: "JsonDocument"
second_title: "Aspose.Font für C++"
description: "Wie verwendet man die System::Text::Json::JsonDocument Klasse in C++."
type: docs
weight: 600
url: /de/cpp/system.text.json/jsondocument/
---
## JsonDocument class




```cpp
class JsonDocument : public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Dispose](./dispose/)() override | Tut nichts. |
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
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
