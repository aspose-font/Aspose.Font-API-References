---
title: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode metodo"
linktitle: "GidToUnicode"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Ttf::TtfEncoding::GidToUnicode metodo. Decodifica l'ID del glifo in Unicode. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe (GlyphStringId). L'ID di TTF è un indice intero, istanza della classe (GlyphUInt32Id) in C++."
type: docs
weight: 400
url: /it/cpp/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding::GidToUnicode method


Decodifica l'ID del glifo in Unicode. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di font. Per esempio: l'ID di [Type1](../../../aspose.font.type1/) è un nome di glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Ttf::TtfEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identificatore del glifo del simbolo da decodificare. |

### ReturnValue

Valore Unicode relativo all'ID del glifo fornito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
