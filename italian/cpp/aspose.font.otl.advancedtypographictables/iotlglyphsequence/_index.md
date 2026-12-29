---
title: "classe Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence"
linktitle: "IOtlGlyphSequence"
second_title: "Aspose.Font per C++"
description: "classe Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence. Dichiarazione di un insieme di glifi che devono essere gestiti come blocco unico durante la formattazione del testo per i font OTL in C++."
type: docs
weight: 400
url: /it/cpp/aspose.font.otl.advancedtypographictables/iotlglyphsequence/
---
## IOtlGlyphSequence class


Dichiara un insieme di glifi che devono essere gestiti come blocco unico durante la modellazione del testo per i font OTL.

```cpp
class IOtlGlyphSequence : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [get_GlyphCount](./get_glyphcount/)() | Conteggio di tutti i glifi. |
| virtual [get_Glyphs](./get_glyphs/)() | Ottiene la collezione di tutti i glifi. |
| virtual [idx_get](./idx_get/)(int32_t) | Ottiene il [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| virtual [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Imposta il [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| virtual [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) | Inserisce una collezione di elementi di tipo [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| virtual [RemoveAt](./removeat/)(int32_t) | Rimuove il glifo all'indice specificato. |
| virtual [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) | Aggiorna i dati del contesto del glifo all'indice specificato. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
