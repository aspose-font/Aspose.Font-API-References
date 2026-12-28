---
title: "Aspose::Font::TtfTables::TtfStatTable::AxisRecord klass"
linktitle: "AxisRecord"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfTables::TtfStatTable::AxisRecord klass. Representerar Axis Record‑struktur. Spec: axelposten ger information om en enskild designaxel i C++."
type: docs
weight: 1300
url: /sv/cpp/aspose.font.ttftables/ttfstattable/axisrecord/
---
## AxisRecord class


Representerar Axis Record‑struktur. Spec: axelposten ger information om en enskild designaxel.

```cpp
class AxisRecord : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AxisRecord](./axisrecord/)(const System::String\&, uint16_t, uint16_t) | Konstruktor. |
| [get_AxisNameId](./get_axisnameid/)() const | Returnerar axisNameID‑fältet. Spec: axisNameID‑fältet tillhandahåller ett namn‑ID som kan användas för att hämta strängar från 'name'-tabellen som kan användas för att referera till axeln i applikationens användargränssnitt. |
| [get_AxisOrdering](./get_axisordering/)() const | Returnerar axisOrdering‑fältet. Spec: Ett värde som applikationer kan använda för att bestämma primär sortering av ansiktsnamn, eller för ordning av etiketter när familje‑ eller ansiktsnamn komponeras. |
| [get_Tag](./get_tag/)() const | Returnerar en tagg som identifierar designvariationsaxeln. Spec: Varje axelpost har en tagg som betecknar axeln. Taggvärden måste följa reglerna för axel‑taggar som beskrivs i OpenType Design‑Variation Axis Tag Registry. |
## Se även

* Class [Object](../../../system/object/)
* Class [TtfStatTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
