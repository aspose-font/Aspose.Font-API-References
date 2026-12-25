---
title: "Metodo Aspose::Font::Ttf::TtfFont::GetGlyphById"
linktitle: "GetGlyphById"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::Ttf::TtfFont::GetGlyphById. Restituisce il glifo tramite l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di Font. L'ID del glifo del Font TTF può essere un'istanza della classe (GlyphStringId) o della classe (GlyphUInt32Id). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di Font CFF interno, le strutture CFF sono utilizzate per indirizzare i glifi per nome in C++."
type: docs
weight: 1800
url: /it/cpp/aspose.font.ttf/ttffont/getglyphbyid/
---
## TtfFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Restituisce il glifo tramite l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di Font. L'ID del glifo del TTF [Font](../../../aspose.font/font/) può essere un'istanza della classe ([GlyphStringId](../)) o della classe ([GlyphUInt32Id](../)). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di [Font](../../../aspose.font/font/) CFF interno, le strutture CFF sono utilizzate per indirizzare i glifi per nome.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Id del glifo. |

### ReturnValue

Glifo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const System::String\&) method


Restituisce il glifo tramite il nome del glifo. L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di [Font](../../../aspose.font/font/) CFF interno, le strutture CFF sono utilizzate per indirizzare i glifi per nome.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const System::String &glyphName)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphName | const System::String\& | Identificatore di stringa del glifo. |

### ReturnValue

Glifo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphById(const uint32_t\&) method


Restituisce il glifo per ID glifo.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Ttf::TtfFont::GetGlyphById(const uint32_t &id)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | const uint32_t\& | Indice del glifo. |

### ReturnValue

Glifo.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
