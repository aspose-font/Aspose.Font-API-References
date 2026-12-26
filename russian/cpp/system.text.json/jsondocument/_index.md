---
title: "System::Text::Json::JsonDocument класс"
linktitle: "JsonDocument"
second_title: "Aspose.Font для C++"
description: "Как использовать класс System::Text::Json::JsonDocument в C++."
type: docs
weight: 600
url: /ru/cpp/system.text.json/jsondocument/
---
## JsonDocument class




```cpp
class JsonDocument : public System::IDisposable
```

## Методы

| Метод | Описание |
| --- | --- |
| [Dispose](./dispose/)() override | Ничего не делает. |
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
## См. также

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Font for C++](../../)
