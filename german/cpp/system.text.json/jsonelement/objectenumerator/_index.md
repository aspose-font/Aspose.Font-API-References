---
title: "System::Text::Json::JsonElement::ObjectEnumerator-Klasse"
linktitle: "ObjectEnumerator"
second_title: "Aspose.Font für C++"
description: "Wie man die System::Text::Json::JsonElement::ObjectEnumerator-Klasse in C++ verwendet."
type: docs
weight: 5500
url: /de/cpp/system.text.json/jsonelement/objectenumerator/
---
## ObjectEnumerator class




```cpp
class ObjectEnumerator : public System::Collections::Generic::IEnumerator<JsonProperty>,
                         public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| [Dispose](./dispose/)() override | Tut nichts. |
| [get_Current](./get_current/)() const override | Liest das aktuelle Element. |
| [GetEnumerator](./getenumerator/)() |  |
| [MoveNext](./movenext/)() override | Bewegt den Enumerator zum nächsten Element. Wenn zuvor kein Element referenziert wurde, wird die Referenz auf das erste verfügbare Element gesetzt. Wenn das Ende des Containers erreicht ist, passiert nichts. |
| [ObjectEnumerator](./objectenumerator/)() |  |
| [ObjectEnumerator](./objectenumerator/)(JsonElement, int32_t) |  |
| [Reset](./reset/)() override | Setzt den Enumerator auf die Position vor dem ersten Element zurück. |
## Siehe auch

* Class [IEnumerator](../../../system.collections.generic/ienumerator/)
* Class [JsonElement](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Font for C++](../../../)
