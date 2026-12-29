---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions Klasse"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions Klasse. Stellt Optionen für die Konvertierung einer TrueType‑Schrift in das CFF‑Format in C++ dar."
type: docs
weight: 300
url: /de/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Stellt Optionen für die Konvertierung einer TrueType‑Schrift in das CFF‑Format dar.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Gibt den Namen der beim Konvertieren einer TrueType‑Schrift in CFF erstellten CFF‑Schrift an. Wenn leer, wird der Name der ursprünglichen TrueType‑Schrift verwendet. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Gibt an, ob beim Konvertieren einer TrueType‑Schrift in CFF eine CID‑basierte CFF‑Schrift erzeugt werden soll. Wenn **true**, wird eine CID‑basierte CFF‑Schrift erzeugt, die bis zu 65.535 Glyphen der ursprünglichen TrueType‑Schrift erhalten kann, jedoch ohne Kodierungsinformationen. Wenn **false**, wird eine reguläre CFF‑Schrift erzeugt, bei der Kodierungsinformationen erhalten bleiben, jedoch die Anzahl der kodierten Glyphen auf 255 begrenzt ist. Der Standardwert ist true. |
| [get_Ordering](./get_ordering/)() const | Gibt die Ordering‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist \"Identity\". |
| [get_Registry](./get_registry/)() const | Gibt die Registry‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist \"Adobe\". |
| [get_Supplement](./get_supplement/)() const | Gibt die Supplement‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Strategie, die zum Aktualisieren von Zeichenketten in der CFF‑String‑INDEX‑Struktur beim Konvertieren einer Schrift von TTF nach CFF verwendet wird. Die Option [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) wird standardmäßig verwendet. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Gibt den Namen der beim Konvertieren einer TrueType‑Schrift in CFF erstellten CFF‑Schrift an. Wenn leer, wird der Name der ursprünglichen TrueType‑Schrift verwendet. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Gibt an, ob beim Konvertieren einer TrueType‑Schrift in CFF eine CID‑basierte CFF‑Schrift erzeugt werden soll. Wenn **true**, wird eine CID‑basierte CFF‑Schrift erzeugt, die bis zu 65.535 Glyphen der ursprünglichen TrueType‑Schrift erhalten kann, jedoch ohne Kodierungsinformationen. Wenn **false**, wird eine reguläre CFF‑Schrift erzeugt, bei der Kodierungsinformationen erhalten bleiben, jedoch die Anzahl der kodierten Glyphen auf 255 begrenzt ist. Der Standardwert ist true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Gibt die Ordering‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist \"Identity\". |
| [set_Registry](./set_registry/)(const System::String\&) | Gibt die Registry‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist \"Adobe\". |
| [set_Supplement](./set_supplement/)(int32_t) | Gibt die Supplement‑Komponente des ROS (Registry, Ordering, Supplement) Operators für die erzeugte CID‑basierte CFF‑Schrift an. Dieser Wert wird nur verwendet, wenn [GenerateCIDKeyedFont](../) auf **true** gesetzt ist. Der Standardwert ist 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Strategie, die zum Aktualisieren von Zeichenketten in der CFF‑String‑INDEX‑Struktur beim Konvertieren einer Schrift von TTF nach CFF verwendet wird. Die Option [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) wird standardmäßig verwendet. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Siehe auch

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
