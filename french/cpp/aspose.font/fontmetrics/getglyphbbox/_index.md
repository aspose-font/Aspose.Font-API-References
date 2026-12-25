---
title: "Aspose::Font::FontMetrics::GetGlyphBBox méthode"
linktitle: "GetGlyphBBox"
second_title: "Aspose.Font pour C++"
description: "Aspose::Font::FontMetrics::GetGlyphBBox méthode. Retourne le BBox du glyphe. Retourne FontBBox si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques en C++."
type: docs
weight: 1300
url: /fr/cpp/aspose.font/fontmetrics/getglyphbbox/
---
## FontMetrics::GetGlyphBBox method


Retourne le BBox du glyphe. Retourne [FontBBox](../../fontbbox/) si le BBox n'était pas défini pour le glyphe. Peut être remplacé par des héritiers d'encodage de police spécifiques.

```cpp
System::SharedPtr<Aspose::Font::FontBBox> Aspose::Font::FontMetrics::GetGlyphBBox(const System::SharedPtr<Glyphs::GlyphId> &glyphId) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| glyphId | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identifiant du glyphe. |

### ReturnValue

BBox du glyphe.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [FontBBox](../../fontbbox/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [FontMetrics](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
