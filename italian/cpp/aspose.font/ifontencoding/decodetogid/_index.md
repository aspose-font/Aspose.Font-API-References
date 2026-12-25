---
title: "Metodo Aspose::Font::IFontEncoding::DecodeToGid"
linktitle: "DecodeToGid"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::IFontEncoding::DecodeToGid. Decodifica un codice carattere e restituisce l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di Type1 è un nome di glifo, istanza della classe (GlyphStringId). L'ID di TTF è un indice intero, istanza della classe (GlyphUInt32Id). Nota: il codice carattere non è necessariamente un Unicode. Il codice carattere è un indice di carattere nella \"tabella\" di codifica del Font in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding::DecodeToGid method


Decodifica un codice carattere e restituisce l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di font. Per esempio: l'ID di [Type1](../../../aspose.font.type1/) è un nome di glifo, istanza della classe ([GlyphStringId](../)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../)). Nota: il codice carattere non è necessariamente un Unicode. Il codice carattere è un indice di carattere nella codifica "tabella" di [Font](../../font/).

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGid(uint32_t charCode)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| charCode | uint32_t | Codice carattere per cui ottenere l'identificatore del glifo. |

### ReturnValue

Identificatore del glifo relativo al charCode fornito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
