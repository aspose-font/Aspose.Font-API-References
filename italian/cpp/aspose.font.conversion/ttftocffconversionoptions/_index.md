---
title: "Classe Aspose::Font::Conversion::TtfToCffConversionOptions"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font per C++"
description: "Classe Aspose::Font::Conversion::TtfToCffConversionOptions. Rappresenta le opzioni per convertire un font TrueType in formato CFF in C++."
type: docs
weight: 300
url: /it/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Rappresenta le opzioni per convertire un font TrueType in formato CFF.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Specifica il nome del font CFF creato durante la conversione di un font TrueType in CFF. Se vuoto, viene usato il nome del font TrueType originale. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Specifica se generare un font CFF con chiave CID durante la conversione di un font TrueType in CFF. Se **true**, viene generato un font CFF con chiave CID, consentendo di preservare fino a 65.535 glifi dal font TrueType originale, ma senza informazioni di codifica. Se **false**, viene generato un font CFF normale, consentendo di preservare le informazioni di codifica, ma limitando il numero di glifi codificati a 255. Il valore predefinito è true. |
| [get_Ordering](./get_ordering/)() const | Specifica il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è "Identity". |
| [get_Registry](./get_registry/)() const | Specifica il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è "Adobe". |
| [get_Supplement](./get_supplement/)() const | Specifica il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione di un font da TTF a formato CFF. L'opzione [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) è usata per impostazione predefinita. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Specifica il nome del font CFF creato durante la conversione di un font TrueType in CFF. Se vuoto, viene usato il nome del font TrueType originale. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Specifica se generare un font CFF con chiave CID durante la conversione di un font TrueType in CFF. Se **true**, viene generato un font CFF con chiave CID, consentendo di preservare fino a 65.535 glifi dal font TrueType originale, ma senza informazioni di codifica. Se **false**, viene generato un font CFF normale, consentendo di preservare le informazioni di codifica, ma limitando il numero di glifi codificati a 255. Il valore predefinito è true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Specifica il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Specifica il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Specifica il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. Questo valore è usato solo quando [GenerateCIDKeyedFont](../) è impostato su **true**. Il valore predefinito è 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione di un font da TTF a formato CFF. L'opzione [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) è usata per impostazione predefinita. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Vedi anche

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
