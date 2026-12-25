---
title: "Metodo GetGlyphById di Aspose::Font::Glyphs::IGlyphAccessor"
linktitle: "GetGlyphById"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById metodo. Restituisce il glifo per ID glifo. L'ID glifo è un numero unico per un glifo, dipendente dal tipo di carattere. GlyphId - oggetto derivato. Per esempio: l'ID di Type1''s è un nome di glifo, istanza della classe (GlyphStringId). L'ID di TTF''s è un indice intero, istanza della classe (GlyphUInt32Id) in C++."
type: docs
weight: 300
url: /it/cpp/aspose.font.glyphs/iglyphaccessor/getglyphbyid/
---
## IGlyphAccessor::GetGlyphById method


Restituisce il glifo per ID glifo. [Glyph](../../glyph/) ID è un numero unico per un glifo, dipendente dal tipo di carattere. [GlyphId](../../glyphid/) - oggetto derivato. Per esempio: l'ID di [Type1](../../../aspose.font.type1/)'s è un nome di glifo, istanza della classe ([GlyphStringId](../../glyphstringid/)). L'ID di TTF è un indice intero, istanza della classe ([GlyphUInt32Id](../../glyphuint32id/)).

```cpp
virtual System::SharedPtr<Glyph> Aspose::Font::Glyphs::IGlyphAccessor::GetGlyphById(const System::SharedPtr<GlyphId> &id)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | const System::SharedPtr\<GlyphId\>\& | ID glifo. |

### ReturnValue

[Glyph](../../glyph/)

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../glyph/)
* Class [GlyphId](../../glyphid/)
* Class [IGlyphAccessor](../)
* Namespace [Aspose::Font::Glyphs](../../)
* Library [Aspose.Font for C++](../../../)
