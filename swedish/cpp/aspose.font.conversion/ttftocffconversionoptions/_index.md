---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions klass"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions klass. Representerar alternativ för att konvertera ett TrueType-typsnitt till CFF-format i C++."
type: docs
weight: 300
url: /sv/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Representerar alternativ för att konvertera ett TrueType‑teckensnitt till CFF‑format.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Anger namnet på CFF-typsnittet som skapas när ett TrueType-typsnitt konverteras till CFF. Om det är tomt används namnet på det ursprungliga TrueType-typsnittet. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Anger om ett CID‑nycklat CFF-typsnitt ska genereras när ett TrueType-typsnitt konverteras till CFF. Om **true** genereras ett CID‑nycklat CFF-typsnitt, vilket möjliggör att upp till 65 535 glyfer från det ursprungliga TrueType-typsnittet bevaras, men utan kodningsinformation. Om **false** genereras ett vanligt CFF-typsnitt, vilket möjliggör att kodningsinformation bevaras, men begränsar antalet kodade glyfer till 255. Standardvärdet är true. |
| [get_Ordering](./get_ordering/)() const | Anger Ordering‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är "Identity". |
| [get_Registry](./get_registry/)() const | Anger Registry‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är "Adobe". |
| [get_Supplement](./get_supplement/)() const | Anger Supplement‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Strategi som används för att uppdatera strängar i CFF String INDEX‑strukturen när ett typsnitt konverteras från TTF till CFF-format. Alternativet [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) används som standard. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Anger namnet på CFF-typsnittet som skapas när ett TrueType-typsnitt konverteras till CFF. Om det är tomt används namnet på det ursprungliga TrueType-typsnittet. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Anger om ett CID‑nycklat CFF-typsnitt ska genereras när ett TrueType-typsnitt konverteras till CFF. Om **true** genereras ett CID‑nycklat CFF-typsnitt, vilket möjliggör att upp till 65 535 glyfer från det ursprungliga TrueType-typsnittet bevaras, men utan kodningsinformation. Om **false** genereras ett vanligt CFF-typsnitt, vilket möjliggör att kodningsinformation bevaras, men begränsar antalet kodade glyfer till 255. Standardvärdet är true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Anger Ordering‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Anger Registry‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Anger Supplement‑komponenten i ROS‑operatorn (Registry, Ordering, Supplement) för det genererade CID‑nycklade CFF-typsnittet. Detta värde används endast när [GenerateCIDKeyedFont](../) är satt till **true**. Standardvärdet är 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Strategi som används för att uppdatera strängar i CFF String INDEX‑strukturen när ett typsnitt konverteras från TTF till CFF-format. Alternativet [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) används som standard. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Se även

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
