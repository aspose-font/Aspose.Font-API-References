---
title: "Aspose::Font::MultiLanguageString Klasse"
linktitle: "MultiLanguageString"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::MultiLanguageString Klasse. Repräsentiert einen mehrsprachigen String in C++."
type: docs
weight: 2800
url: /de/cpp/aspose.font/multilanguagestring/
---
## MultiLanguageString class


Stellt einen mehrsprachigen String dar.

```cpp
class MultiLanguageString : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [AddLanguageString](./addlanguagestring/)(const System::String\&, int32_t) | Fügt einen String einer bestimmten Sprache hinzu. |
| [ContainsString](./containsstring/)(const System::String\&) | Gibt true zurück, wenn der String in allen Sprach-Strings enthalten ist. |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | Gibt true zurück, wenn Objekte als gleich betrachtet werden. |
| [get_IsEmpty](./get_isempty/)() | True, wenn [MultiLanguageString](./) keine Sprach-Strings hat. |
| [GetAllLanguageIds](./getalllanguageids/)() | Ermittelt Sprachkennungen für alle Strings oder ein leeres Array, wenn keine Strings vorhanden sind. |
| [GetAllStrings](./getallstrings/)() | Gibt alle Strings aller Sprachen zurück. |
| [GetEnglishString](./getenglishstring/)() | Gibt den englischen String zurück, falls gefunden. Andernfalls wird der erste nicht-englische String zurückgegeben. |
| [GetHashCode](./gethashcode/)() const override | Implementierung von GetHashCode. |
| [GetStringForLanguageId](./getstringforlanguageid/)(int32_t) | Gibt den zum übergebenen Sprachkennzeichen zugehörigen String zurück, falls gefunden. Andernfalls ein leerer String. |
| [MultiLanguageString](./multilanguagestring/)() | Erstellt einen leeren mehrsprachigen String. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
