---
title: "Aspose::Font::Cff::CffFont::GetGlyphById méthode"
linktitle: "GetGlyphById"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::Cff::CffFont::GetGlyphById méthode. Retourne le glyphe par son identifiant de glyphe. L’identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L’identifiant de glyphe de la police CFF peut être une instance de la classe (GlyphStringId) ou de la classe (GlyphUInt32Id) en C++."
type: docs
weight: 1800
url: /fr/cpp/aspose.font.cff/cfffont/getglyphbyid/
---
## CffFont::GetGlyphById(const System::SharedPtr\<Glyphs::GlyphId\>\&) method


Retourne le glyphe par son identifiant de glyphe. L’identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L’identifiant de glyphe du CFF [Font](../../../aspose.font/font/) peut être une instance de la classe ([GlyphStringId](../)) ou de la classe ([GlyphUInt32Id](../)).

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::SharedPtr<Glyphs::GlyphId> &id) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identifiant du glyphe. |

### ReturnValue

Glyphe.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const System::String\&) method


Renvoie le glyphe par son nom.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const System::String &glyphName)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| glyphName | const System::String\& | Nom du glyphe. |

### ReturnValue

Glyphe.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [String](../../../system/string/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
## CffFont::GetGlyphById(const uint32_t\&) method


Renvoie le glyphe par son identifiant.

```cpp
System::SharedPtr<Glyphs::Glyph> Aspose::Font::Cff::CffFont::GetGlyphById(const uint32_t &id)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| id | const uint32_t\& | Identifiant du glyphe. |

### ReturnValue

Glyphe.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Glyph](../../../aspose.font.glyphs/glyph/)
* Class [CffFont](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
