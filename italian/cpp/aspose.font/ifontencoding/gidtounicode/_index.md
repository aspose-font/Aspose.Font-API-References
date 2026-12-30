---
title: "Metodo Aspose::Font::IFontEncoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::IFontEncoding::GidToUnicode. Decodifica Gid in Unicode. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe (GlyphStringId). L'ID di TTF è un indice intero, istanza della classe (GlyphUInt32Id) in C++."
type: docs
weight: 400
url: /it/cpp/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding::GidToUnicode method


Decodifica Gid in Unicode. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di [Type1](../../../aspose.font.type1/) è un nome di glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)).

```cpp
virtual uint32_t Aspose::Font::IFontEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identificatore del glifo del simbolo da decodificare. |

### ReturnValue

Valore Unicode relativo all'ID del glifo fornito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
