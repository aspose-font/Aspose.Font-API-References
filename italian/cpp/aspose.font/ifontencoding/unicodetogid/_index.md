---
title: "Metodo Aspose::Font::IFontEncoding::UnicodeToGid"
linktitle: "UnicodeToGid"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::IFontEncoding::UnicodeToGid. Decodifica un Unicode e restituisce l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe (GlyphStringId). L'ID di TTF è un indice intero, istanza della classe (GlyphUInt32Id) in C++."
type: docs
weight: 500
url: /it/cpp/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding::UnicodeToGid method


Decodifica un Unicode e restituisce l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di [Type1](../../../aspose.font.type1/) è un nome di glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)).

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::UnicodeToGid(uint32_t unicode)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| unicode | uint32_t | Unicode per ottenere l'identificatore del glifo. |

### ReturnValue

Identificatore del glifo relativo all'unicode fornito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
