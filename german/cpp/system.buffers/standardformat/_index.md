---
title: "System::Buffers::StandardFormat-Klasse"
linktitle: "StandardFormat"
second_title: "Aspose.Font für C++"
description: "System::Buffers::StandardFormat-Klasse. Stellt einen Standardformat‑Spezifizierer mit optionaler Genauigkeit dar. Sie kapselt ein Formatsymbol (ein einzelnes Zeichen, z. B. ''D'', ''X'', ''O'' oder ''\\0'' für das Standardformat) und eine optionale Genauigkeit im Bereich [0, 99]. Dieser Typ sollte auf dem Stack alloziert und Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die System::SmartPtr‑Klasse, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 1000
url: /de/cpp/system.buffers/standardformat/
---
## StandardFormat class


Stellt einen Standardformat‑Spezifizierer mit optionaler Genauigkeit dar. Er kapselt ein Formatsymbol (ein einzelnes Zeichen, z. B. 'D', 'X', 'O' oder '\0' für das Standardformat) und eine optionale Genauigkeit im Bereich [0, 99]. Dieser Typ sollte auf dem Stack alloziert und Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die [System::SmartPtr](../../system/smartptr/)-Klasse, um Objekte dieses Typs zu verwalten.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Bestimmt, ob die aktuelle Instanz gleich der angegebenen ist. |
| [get_Format](./get_format/)() const | Liefert das Standardsymbol des Formats. |
| [get_IsDefault](./get_isdefault/)() const | Bestimmt, ob diese Instanz das Standardformat darstellt. |
| [get_Precision](./get_precision/)() const | Liefert die Präzision (Anzahl der Stellen) für dieses Format oder NoPrecision, falls keine vorhanden ist. |
| [GetHashCode](./gethashcode/)() const | Gibt einen Hashcode für das aktuelle [StandardFormat](./) zurück. |
| [StandardFormat](./standardformat/)() | Konstruiert ein Standard-[StandardFormat](./), das das Standardformat darstellt. |
| explicit [StandardFormat](./standardformat/)(char_t) | Konstruiert ein [StandardFormat](./) mit dem angegebenen Formatsymbol und ohne Präzision. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Konstruiert ein [StandardFormat](./) mit dem angegebenen Formatsymbol und Präzision. |
| [ToString](./tostring/)() const | Gibt eine Zeichenkettenrepräsentation des aktuellen [StandardFormat](./) zurück. Standardformat-Instanzen werden als "default" dargestellt; andernfalls besteht die Darstellung aus dem Formatsymbol, optional gefolgt von der Präzision, z. B. "X", "X4", "O". |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Das Symbol, das das Standardformat darstellt. Eine Instanz, deren Format diesem Wert entspricht (und deren Präzision NoPrecision ist), wird als Standard betrachtet. |
| static constexpr [NoPrecision](./noprecision/) | Der maximal mögliche Präzisionswert, der angegeben werden kann. Eine Präzision dieses Wertes bedeutet "keine explizite Präzision". |
## Siehe auch

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
