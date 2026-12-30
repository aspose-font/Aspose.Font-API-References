---
title: "StreamSource"
linktitle: "Aspose::Font::Sources::StreamSource‑klass. Definierar ett sätt att hämta en filström när den behövs i C++."
second_title: "Aspose.Font för C++"
description: "Klonar stream‑källobjektet."
type: docs
weight: 500
url: /sv/cpp/aspose.font.sources/streamsource/
---
## StreamSource class


Definierar ett sätt att få en filström när den behövs.

```cpp
class StreamSource : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| virtual [Clone](./clone/)() | Hämtar förskjutning inom källan. |
| [get_Offset](./get_offset/)() const | Returnerar [Font](../../aspose.font/font/)‑ström. |
| virtual [GetFontStream](./getfontstream/)() | Avärvande klasser kan förhindra att strömmen stängs. Returnerar true om stream‑källan vill att strömmen ska stängas efter användning. Annars returneras false. |
| virtual [MustCloseAfterUse](./mustcloseafteruse/)() | Ställer in förskjutning inom källan. |
| [set_Offset](./set_offset/)(int64_t) | Initierar stream‑källinstans. |
| [StreamSource](./streamsource/)() | Aspose::Font::Sources::ByteContentStreamSource‑klass |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Sources](../)
* Library [Aspose.Font for C++](../../)
