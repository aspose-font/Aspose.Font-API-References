---
title: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font pour C++"
description: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData. Représente les données géométriques du glyphe en C++."
type: docs
weight: 900
url: /fr/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Représente les données géométriques du glyphe.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_Width](./get_width/)() const | largeur géométrique du glyphe |
| [get_XAdvance](./get_xadvance/)() const | avance du glyphe en x |
| [get_XOffset](./get_xoffset/)() const | décalage x du glyphe |
| [get_XPlacement](./get_xplacement/)() const | position x du glyphe |
| [get_YAdvance](./get_yadvance/)() const | avance du glyphe en y |
| [get_YOffset](./get_yoffset/)() const | décalage y du glyphe |
| [get_YPlacement](./get_yplacement/)() const | position y du glyphe |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | largeur géométrique du glyphe |
| [set_XAdvance](./set_xadvance/)(int32_t) | avance du glyphe en x |
| [set_XOffset](./set_xoffset/)(int32_t) | décalage x du glyphe |
| [set_XPlacement](./set_xplacement/)(int32_t) | position x du glyphe |
| [set_YAdvance](./set_yadvance/)(int32_t) | avance du glyphe en y |
| [set_YOffset](./set_yoffset/)(int32_t) | décalage y du glyphe |
| [set_YPlacement](./set_yplacement/)(int32_t) | position y du glyphe |
## Champs

| Champ | Description |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Indicateur de service. Nécessaire pour exclure les calculs multiples des champs XOffset/YXOffset lors de l'exécution d'une logique spéciale pour calculer ces décalages. |
| [OriginX](./originx/) | Champ de service. Il n'est pas présent dans les données de police OTL, mais cette valeur (position x) est utilisée pour calculer XOffset par une logique spéciale après l'application de tous les lookups de positionnement. Nécessaire pour le calcul des coordonnées du glyphe de marque associé. |
| [OriginY](./originy/) | Champ de service. Il n'est pas présent dans les données de police OTL, mais cette valeur (position y) est utilisée pour calculer YOffset par une logique spéciale après l'application de tous les lookups de positionnement. Nécessaire pour le calcul des coordonnées du glyphe de marque associé. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
