---
title: "System::Buffers::Text::Base64‑Klasse"
linktitle: "Base64"
second_title: "Aspose.Font für C++"
description: "System::Buffers::Text::Base64‑Klasse. Stellt Methoden zum Konvertieren zwischen Binärdaten und UTF‑8‑kodiertem Text im Base‑64‑Format in C++ bereit."
type: docs
weight: 100
url: /de/cpp/system.buffers.text/base64/
---
## Base64 class


Stellt Methoden zum Konvertieren zwischen Binärdaten und UTF-8‑kodiertem Text im Base‑64‑Format bereit.

```cpp
class Base64
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [DecodeFromUtf8](./decodefromutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Dekodiert UTF‑8‑kodierten Base‑64‑Text in eine Byte‑Spanne. |
| static [DecodeFromUtf8InPlace](./decodefromutf8inplace/)(Span\<uint8_t\>, int32_t\&) | Dekodiert UTF‑8‑kodierten Base‑64‑Text inplace. |
| static [EncodeToUtf8](./encodetoutf8/)(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t\&, int32_t\&) | Kodiert die Byte‑Spanne in UTF‑8‑kodierten Base‑64‑Text. |
| static [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(int32_t) | Ermittelt die maximale Anzahl von Bytes, die durch Dekodieren der angegebenen Anzahl von UTF‑8‑Base‑64‑Bytes erzeugt werden. |
| static [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(int32_t) | Ermittelt die maximale Anzahl von UTF‑8‑Bytes, die durch Kodieren der angegebenen Anzahl von Bytes erzeugt werden. |
## Siehe auch

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Font for C++](../../)
