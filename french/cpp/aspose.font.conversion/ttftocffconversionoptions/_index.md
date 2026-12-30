---
title: "Classe Aspose::Font::Conversion::TtfToCffConversionOptions"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font pour C++"
description: "Classe Aspose::Font::Conversion::TtfToCffConversionOptions. Représente les options de conversion d’une police TrueType au format CFF en C++."
type: docs
weight: 300
url: /fr/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Représente les options pour convertir une police TrueType au format CFF.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Spécifie le nom de la police CFF créée lors de la conversion d’une police TrueType en CFF. Si vide, le nom de la police TrueType originale est utilisé. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Spécifie s’il faut générer une police CFF à clé CID lors de la conversion d’une police TrueType en CFF. Si **true**, une police CFF à clé CID est générée, permettant de conserver jusqu’à 65 535 glyphes de la police TrueType originale, mais sans les informations d’encodage. Si **false**, une police CFF standard est générée, permettant de conserver les informations d’encodage, mais limitant le nombre de glyphes encodés à 255. La valeur par défaut est **true**. |
| [get_Ordering](./get_ordering/)() const | Spécifie le composant Ordering de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est "Identity". |
| [get_Registry](./get_registry/)() const | Spécifie le composant Registry de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est "Adobe". |
| [get_Supplement](./get_supplement/)() const | Spécifie le composant Supplement de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d’une police du format TTF vers CFF. L’option [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) est utilisée par défaut. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Spécifie le nom de la police CFF créée lors de la conversion d’une police TrueType en CFF. Si vide, le nom de la police TrueType originale est utilisé. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Spécifie s’il faut générer une police CFF à clé CID lors de la conversion d’une police TrueType en CFF. Si **true**, une police CFF à clé CID est générée, permettant de conserver jusqu’à 65 535 glyphes de la police TrueType originale, mais sans les informations d’encodage. Si **false**, une police CFF standard est générée, permettant de conserver les informations d’encodage, mais limitant le nombre de glyphes encodés à 255. La valeur par défaut est **true**. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Spécifie le composant Ordering de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Spécifie le composant Registry de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Spécifie le composant Supplement de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clé CID générée. Cette valeur n’est utilisée que lorsque [GenerateCIDKeyedFont](../) est définie sur **true**. La valeur par défaut est 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d’une police du format TTF vers CFF. L’option [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) est utilisée par défaut. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Voir aussi

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
