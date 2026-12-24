---
title: "System::Drawing::StringFormat Klasse"
linktitle: "StringFormat"
second_title: "Aspose.Font für C++"
description: "System::Drawing::StringFormat Klasse. Kapselt Informationen zur Textlayout, Anzeige-Manipulationen und OpenType-Funktionen. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 2500
url: /de/cpp/system.drawing/stringformat/
---
## StringFormat class


Kapselt Informationen zur Textlayout, Anzeige-Manipulationen und OpenType-Funktionen. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class StringFormat : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Clone](./clone/)() | Gibt eine exakte Kopie des aktuellen Objekts zurück. |
| [get_Alignment](./get_alignment/)() const | Gibt einen Wert zurück, der die horizontale Ausrichtung der Zeichenkette angibt. |
| [get_DigitSubstitutionLanguage](./get_digitsubstitutionlanguage/)() const | Gibt einen Wert zurück, der die Sprache angibt, die verwendet wird, wenn lokale Ziffern durch westliche Ziffern ersetzt werden. |
| [get_DigitSubstitutionMethod](./get_digitsubstitutionmethod/)() const | Gibt die Methode zur Ziffernersetzung zurück. |
| [get_FormatFlags](./get_formatflags/)() const | Gibt eine bitweise Kombination von [StringFormatFlags](../stringformatflags/) zurück, die das vom aktuellen Objekt dargestellte Zeichenkettenformat angibt. |
| static [get_GenericDefault](./get_genericdefault/)() | Gibt ein [StringFormat](./)-Objekt zurück, das ein generisches Standardformat darstellt. |
| static [get_GenericTypographic](./get_generictypographic/)() | Gibt ein [StringFormat](./)-Objekt zurück, das ein generisches typografisches Format darstellt. |
| [get_HotkeyPrefix](./get_hotkeyprefix/)() const | Gibt den Wert zurück, der angibt, wie das Hotkey-Präfix angezeigt wird. |
| [get_LineAlignment](./get_linealignment/)() const | Gibt einen Wert zurück, der die vertikale Ausrichtung der Zeichenkette angibt. |
| [get_Trimming](./get_trimming/)() const | Gibt einen Wert zurück, der angibt, wie die Zeichenkette gekürzt wird. |
| [GetCharacterRangesCount](./getcharacterrangescount/)() const | Ermittelt die Größe des [CharacterRange](../characterrange/)-Arrays. |
| [GetTabStops](./gettabstops/)(float\&) const | Gibt die Tabulatoren für das aktuelle [StringFormat](./)-Objekt zurück. |
| [set_Alignment](./set_alignment/)(StringAlignment) | Legt die horizontale Ausrichtung der Zeichenkette fest. |
| [set_FormatFlags](./set_formatflags/)(StringFormatFlags) | Legt die Formatierungsflags der Zeichenkette fest. |
| [set_HotkeyPrefix](./set_hotkeyprefix/)(Text::HotkeyPrefix) | Legt den Wert fest, der angibt, wie das Hotkey-Präfix angezeigt werden soll. |
| [set_LineAlignment](./set_linealignment/)(StringAlignment) | Legt die vertikale Ausrichtung der Zeichenkette fest. |
| [set_Trimming](./set_trimming/)(StringTrimming) | Legt einen Wert fest, der angibt, wie die Zeichenkette beschnitten wird. |
| [SetDigitSubstitution](./setdigitsubstitution/)(int32_t, StringDigitSubstitute) | Legt die Sprache und Methode für die Ziffernersetzung fest. |
| [SetMeasurableCharacterRanges](./setmeasurablecharacterranges/)(const ArrayPtr\<CharacterRange\>\&) | Legt ein Array von [CharacterRange](../characterrange/)-Objekten fest, die die Zeichenbereiche darstellen, die durch einen Aufruf der MeasureCharacterRanges()-Methode gemessen werden. |
| [SetTabStops](./settabstops/)(float, const ArrayPtr\<float\>\&) | Legt die Tabulatoren für das aktuelle [StringFormat](./)-Objekt fest. |
| [StringFormat](./stringformat/)() | Erstellt eine neue Instanz der Klasse [StringFormat](./). |
| [StringFormat](./stringformat/)(StringFormatFlags, int32_t) | Erstellt eine neue Instanz der Klasse [StringFormat](./) mit den angegebenen Formatierungsflags und der Sprache. |
| [StringFormat](./stringformat/)(const SharedPtr\<StringFormat\>\&) | Kopierkonstruktor. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
