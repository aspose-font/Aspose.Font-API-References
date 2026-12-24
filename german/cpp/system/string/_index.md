---
title: "System::String Klasse"
linktitle: "String"
second_title: "Aspose.Font für C++"
description: "System::String Klasse. String‑Klasse, die in der gesamten Bibliothek verwendet wird. Sie ist ein Ersatz für C# System.String beim Übersetzen von Code. Aus Optimierungsgründen wird sie nicht als Unterklasse von Object betrachtet. Dieser Typ sollte auf dem Stack alloziert und an Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die System::SmartPtr Klasse, um Objekte dieses Typs in C++ zu verwalten."
type: docs
weight: 6700
url: /de/cpp/system/string/
---
## String class


[String](./) class used across the library. Is a substitute for C# [System.String](./) when translating code. For optimization reasons, isn't considered an [Object](../object/) subclass. This type should be allocated on stack and passed to functions by value or by reference. Never use [System::SmartPtr](../smartptr/) class to manage objects of this type.

```cpp
class String
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() | [String](./) ist ein Werttyp auf der C++-Seite, der implizit (ohne Vererbung) einige Schnittstellen implementiert. |
| [begin](./begin/)() const | Gibt einen Zeiger auf den Anfang des tatsächlichen String‑Puffers zurück. Allokiert niemals etwas neu. Garantiert nicht, dass der Puffer nullterminiert ist. |
| [Clone](./clone/)() const | Erstellt eine Kopie des aktuellen Strings. |
| static [Compare](./compare/)(const String\&, int, const String\&, int, int, bool) | Less-equal-greater vergleicht zwei Teilstrings. |
| static [Compare](./compare/)(const String\&, int, const String\&, int, int, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) | Less-equal-greater vergleicht zwei Teilstrings. |
| static [Compare](./compare/)(const String\&, const String\&, System::StringComparison) | Less-equal-greater vergleicht zwei Strings. |
| static [Compare](./compare/)(const String\&, int, const String\&, int, int, System::StringComparison) | Less-equal-greater vergleicht zwei Strings. |
| static [Compare](./compare/)(const String\&, const String\&, bool) | Less-equal-greater vergleicht zwei Strings. |
| static [Compare](./compare/)(const String\&, const String\&, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) | Less-equal-greater vergleicht zwei Strings. |
| static [CompareOrdinal](./compareordinal/)(const String\&, const String\&) | Less-equal-greater vergleicht zwei Strings im ordinalen Modus. |
| static [CompareOrdinal](./compareordinal/)(const String\&, int, const String\&, int, int) | Less-equal-greater vergleicht zwei Strings im ordinalen Modus. |
| [CompareTo](./compareto/)(const String\&) const | Vergleicht zwei Strings im 'less-equals-more'-Stil. Verwendet die aktuelle Kultur. |
| static [Concat](./concat/)(const ArrayPtr\<String\>\&) | Verkettet Strings. |
| static [Concat](./concat/)(const String\&, const String\&) | Verkettet Strings. |
| static [Concat](./concat/)(const String\&, const String\&, const String\&) | Verkettet Strings. |
| static [Concat](./concat/)(const String\&, const String\&, const String\&, const String\&) | Verkettet Strings. |
| [Contains](./contains/)(const String\&) const | Prüft, ob str ein Teilstring des aktuellen Strings ist. |
| [Contains](./contains/)(char16_t) const | Überprüft, ob die Zeichenkette das angegebene Zeichen enthält. |
| static [Copy](./copy/)(const String\&) | Erstellt eine Kopie der Zeichenkette. |
| [CopyTo](./copyto/)(int, const ArrayPtr\<char_t\>\&, int, int) const | Kopiert Zeichen der Zeichenkette in vorhandene Array-Elemente. Es wird nicht neu dimensioniert. |
| [end](./end/)() const | Gibt einen Zeiger auf das Ende des aktuellen Zeichenketten-Puffers zurück. Rekonstruiert niemals etwas. Garantiert nicht, dass der Puffer nullterminiert ist. |
| [EndsWith](./endswith/)(const String\&) const | Überprüft, ob die Zeichenkette mit dem angegebenen Teilstring endet. |
| [EndsWith](./endswith/)(const String\&, System::StringComparison) const | Überprüft, ob die Zeichenkette mit dem angegebenen Teilstring endet. |
| [EndsWith](./endswith/)(const String\&, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) const | Überprüft, ob die Zeichenkette mit dem angegebenen Teilstring endet. |
| [Equals](./equals/)(const String\&, System::StringComparison) const | [String](./) Gleichheitsvergleich. Mehrere Modi, die von der Aufzählung [StringComparison](../stringcomparison/) bereitgestellt werden, werden unterstützt. |
| [Equals](./equals/)(const String\&) const | [String](./) Gleichheitsvergleich. Verwendet den Vergleichsmodus [System::StringComparison::Ordinal](../stringcomparison/). |
| static [Equals](./equals/)(const String\&, const String\&) | Vergleicht zwei Zeichenketten mit dem Ordial-Vergleichsmodus. |
| static [Equals](./equals/)(const String\&, const String\&, System::StringComparison) | Vergleicht zwei Zeichenketten. |
| [FastToAscii](./fasttoascii/)(char, int) const | Versucht, ein [String](./) in eine ASCII-Zeichenkette zu konvertieren. |
| static [Format](./format/)(const SharedPtr\<IFormatProvider\>\&, const String\&, const Args\&...) | Formatiert die Zeichenkette im C#-Stil. |
| static [Format](./format/)(std::nullptr_t, const String\&, const Args\&...) | Formatiert die Zeichenkette im C#-Stil. |
| static [Format](./format/)(std::nullptr_t, const char16_t(&), const Args\&...) | Formatiert die Zeichenkette im C#-Stil. |
| static [Format](./format/)(const String\&, const Args\&...) | Formatiert die Zeichenkette im C#-Stil. |
| static [Format](./format/)(const String\&, const System::ArrayPtr\<T\>\&) | Formatiert die Zeichenkette im C#-Stil. |
| static [FromAscii](./fromascii/)(const char *) | Erstellt ein [String](./) aus einer ASCII-Zeichenkette. |
| static [FromAscii](./fromascii/)(const char *, int) | Erstellt ein [String](./) aus einer ASCII-Zeichenkette. |
| static [FromAscii](./fromascii/)(const std::string\&) | Erstellt ein [String](./) aus einer ASCII-Zeichenkette. |
| static [FromUtf16](./fromutf16/)(const std::u16string\&) | Erstellt ein [String](./) aus einer UTF-16-Zeichenkette. |
| static [FromUtf32](./fromutf32/)(const uint32_t *, int32_t) | Erstellt ein [String](./) aus einer UTF-32-Zeichenkette. |
| static [FromUtf8](./fromutf8/)(const char *) | Erstellt ein [String](./) aus einer UTF-8-Zeichenkette. |
| static [FromUtf8](./fromutf8/)(const char *, int) | Erstellt ein [String](./) aus einer UTF-8-Zeichenkette. |
| static [FromUtf8](./fromutf8/)(const uint8_t *) | Erstellt ein [String](./) aus einer UTF-8-Zeichenkette. |
| static [FromUtf8](./fromutf8/)(const std::string\&) | Erstellt ein [String](./) aus einer UTF-8-Zeichenkette. |
| static [FromWCS](./fromwcs/)(const std::wstring\&) | Erstellt ein [String](./) aus einer Wide-String. |
| [get_Length](./get_length/)() const | Ermittelt die Länge der Zeichenkette. |
| [GetHashCode](./gethashcode/)() const | Hashwert der enthaltenen Zeichenkette. Implementiert in ICU, stimmt nicht mit den Hashwerten in C# überein. |
| [IndexOf](./indexof/)(const String\&, System::StringComparison) const | Vorwärtsnachschlagen im Teilstring. |
| [IndexOf](./indexof/)(char_t, int) const | Vorwärtsnachschlagen eines Zeichens. |
| [IndexOf](./indexof/)(char_t, int, int) const | Vorwärtsnachschlagen eines Zeichens im Teilstring. |
| [IndexOf](./indexof/)(const String\&, int) const | Vorwärtsnachschlagen im Teilstring. |
| [IndexOf](./indexof/)(const String\&, int, System::StringComparison) const | Vorwärtsnachschlagen im Teilstring. |
| [IndexOf](./indexof/)(const String\&, int, int, System::StringComparison) const | Vorwärtsnachschlagen im Teilstring. |
| [IndexOf](./indexof/)(const String\&, int, int) const | Vorwärtsnachschlagen im Teilstring. |
| [IndexOfAny](./indexofany/)(char_t, int) const | Vorwärtsnachschlagen eines Zeichens. |
| [IndexOfAny](./indexofany/)(const String\&, int) const | Sucht folglich nach allen Zeichen von str in diesem. Wird das erste Zeichen gefunden, wird seine Position zurückgegeben, andernfalls wird das zweite Zeichen usw. gesucht. |
| [IndexOfAny](./indexofany/)(const ArrayPtr\<char_t\>\&) const | Sucht nach beliebigen der übergebenen Zeichen im gesamten String. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht. |
| [IndexOfAny](./indexofany/)(const ArrayPtr\<char_t\>\&, int32_t) const | Sucht nach beliebigen der übergebenen Zeichen im Teilstring. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht. |
| [IndexOfAny](./indexofany/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const | Sucht nach beliebigen der übergebenen Zeichen im Teilstring. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht. |
| [Insert](./insert/)(int, const String\&) const | Fügt den Teilstring an der angegebenen Position ein. |
| [Is](./is/)(const System::TypeInfo\&) const | Überprüft, ob das Zeichenkettenobjekt vom durch [TypeInfo](../typeinfo/) angegebenen Typ ist. |
| [IsAsciiString](./isasciistring/)() const | Gibt an, ob ein [String](./) nur ASCII‑Symbole enthält. |
| [IsEmpty](./isempty/)() const | Überprüft, ob die Zeichenkette sowohl nicht null als auch leer ist. |
| [IsNormalized](./isnormalized/)(System::Text::NormalizationForm) const | Überprüft, ob die Unicode‑Zeichenkette mit der angegebenen Normalisierungsform normalisiert ist. |
| [IsNull](./isnull/)() const | Überprüft, ob die Zeichenkette als null betrachtet wird. [String](./) ist null, und zwar nur, wenn sie über den [String()](./string/)‑Konstruktor erstellt, verschoben, kopiert oder von einer Null‑Zeichenkette zugewiesen wurde oder die Methode [reset()](./reset/) aufgerufen wurde. |
| [IsNullOrEmpty](./isnullorempty/)() const | Überprüft, ob die Zeichenkette leer ist oder als null betrachtet wird. |
| static [IsNullOrEmpty](./isnullorempty/)(const String\&) | Überprüft, ob die übergebene Zeichenkette null oder leer ist. |
| static [IsNullOrWhiteSpace](./isnullorwhitespace/)(const String\&) | Gibt an, ob eine angegebene Zeichenkette null, leer oder nur aus Leerzeichen besteht. |
| static [Join](./join/)(const String\&, const ArrayPtr\<String\>\&, int, int) | Verbindet ein Array unter Verwendung einer Zeichenkette als Trennzeichen. |
| static [Join](./join/)(const String\&, const System::Details::ArrayView\<String\>\&, int, int) | Verbindet ein Array unter Verwendung einer Zeichenkette als Trennzeichen. |
| static [Join](./join/)(const String\&, const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\&) | Verbindet ein Array unter Verwendung einer Zeichenkette als Trennzeichen. |
| static [Join](./join/)(const String\&, const ArrayPtr\<SharedPtr\<Object\>\>\&) | Verbindet ein Array unter Verwendung einer Zeichenkette als Trennzeichen. |
| [LastIndexOf](./lastindexof/)(const String\&, int) const | Rückwärts‑Suche im Teilstring. |
| [LastIndexOf](./lastindexof/)(const String\&, System::StringComparison) const | Rückwärts‑Suche im Teilstring. |
| [LastIndexOf](./lastindexof/)(const String\&, int, System::StringComparison) const | Rückwärts‑Suche im Teilstring. |
| [LastIndexOf](./lastindexof/)(const String\&, int, int, StringComparison) const | Rückwärts‑Suche im Teilstring. |
| [LastIndexOf](./lastindexof/)(char_t) const | Rückwärts‑Suche nach Zeichen. |
| [LastIndexOf](./lastindexof/)(char_t, int32_t) const | Rückwärts‑Suche nach Zeichen. |
| [LastIndexOf](./lastindexof/)(char_t, int32_t, int32_t) const | Rückwärts‑Suche nach Zeichen. |
| [LastIndexOfAny](./lastindexofany/)(const ArrayPtr\<char_t\>\&) const | Durchsucht die gesamte Zeichenkette rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen der Zeichenkette mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück. |
| [LastIndexOfAny](./lastindexofany/)(const ArrayPtr\<char_t\>\&, int32_t) const | Durchsucht den Teilstring rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen des Teilstrings mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück. |
| [LastIndexOfAny](./lastindexofany/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const | Durchsucht den Teilstring rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen des Teilstrings mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück. |
| [Normalize](./normalize/)() const | Normalisiert die Unicode‑Zeichenkette mit der Normalisierungsform Unicode C. |
| [Normalize](./normalize/)(System::Text::NormalizationForm) const | Normalisiert die Unicode‑Zeichenkette mit der angegebenen Normalisierungsform. |
| [operator ReadOnlySpan< char16_t >](./operatorreadonlyspan_char16_t_/)() const | Konvertiert die Zeichenkette in einen schreibgeschützten Span. |
| [operator!=](./operator!=/)(const String\&) const | Ungleichheits‑Vergleichsoperator. |
| [operator!=](./operator!=/)(std::nullptr_t) const | Überprüft, ob die Zeichenkette nicht null ist. Verwendet dieselbe Logik wie der Aufruf von [IsNull()](./isnull/). |
| [operator+](./operator+/)(const String\&) const | [String](./) Verkettungsoperator. |
| [operator+](./operator+/)(const T\&) const | [String](./) Verkettung mit Zeichenkettenliteral oder Zeichenketten‑Zeiger. |
| [operator+](./operator+/)(char_t) const | Fügt ein Zeichen am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(int) const | Fügt die Zeichenkettenrepräsentation eines Ganzzahlwertes am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(uint32_t) const | Fügt die Zeichenkettenrepräsentation eines vorzeichenlosen Ganzzahlwertes am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(double) const | Fügt die Zeichenkettenrepräsentation eines Gleitkommawertes am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(int64_t) const | Fügt die Zeichenkettenrepräsentation eines Ganzzahlwertes am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(const T\&) const | Fügt die Zeichenkettenrepräsentation eines Werttyp‑Objekts am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(const T\&) const | Fügt die Zeichenkettenrepräsentation eines Werttyp‑Objekts am Ende der Zeichenkette hinzu. |
| [operator+](./operator+/)(T) const | Fügt die String‑Repräsentation eines booleschen Werts am Ende des Strings hinzu. |
| [operator+=](./operator+=/)(char_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(const String\&) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(double) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(uint8_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(int16_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(uint16_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(int32_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(uint32_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(int64_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(uint64_t) | Verkettungszuweisungsoperator. |
| [operator+=](./operator+=/)(T) | Verkettungszuweisungsoperator. |
| [operator<](./operator_/)(const String\&) const | Vergleicht die Reihenfolge von Strings. |
| [operator=](./operator=/)(const String\&) | Zuweisungsoperator. |
| [operator=](./operator=/)(String\&&) | Move‑Zuweisungsoperator. |
| [operator==](./operator==/)(const String\&) const | Gleichheitsvergleichsoperator. |
| [operator==](./operator==/)(std::nullptr_t) const | Prüft, ob der String null ist. Verwendet dieselbe Logik wie der Aufruf von [IsNull()](./isnull/). |
| [operator>](./operator_/)(const String\&) const | Vergleicht die Reihenfolge von Strings. |
| [operator[]](./operator[]/)(int) const | Gibt das Zeichen an der angegebenen Position zurück. |
| [PadLeft](./padleft/)(int, char_t) const | Fügt links vom ursprünglichen String Auffüllzeichen hinzu. |
| [PadRight](./padright/)(int, char_t) const | Fügt rechts vom ursprünglichen String Auffüllzeichen hinzu. |
| [rbegin](./rbegin/)() const | Gibt einen Reverse‑Iterator zum letzten Zeichen (falls vorhanden) des aktuellen String‑Buffers zurück. |
| [Remove](./remove/)(int32_t, int32_t) const | Extrahiert alles außer dem Teilstring aus dem aktuellen String. |
| [rend](./rend/)() const | Gibt einen Reverse‑Iterator zum vor dem ersten Zeichen (falls vorhanden) des aktuellen String‑Buffers zurück. |
| [Replace](./replace/)(char_t, char_t) const | Ersetzt alle Vorkommen eines Zeichens im String. |
| [Replace](./replace/)(const String\&, const String\&) const | Ersetzt alle Vorkommen der Suche in diesem String. |
| [reset](./reset/)() | Setzt den String auf null. Entspricht etwa 'string_variable_name = null' in C#. |
| [SetCharAt](./setcharat/)(int, char_t) | Setzt das Zeichen an der angegebenen Position. |
| [Split](./split/)(char_t, StringSplitOptions) const | Teilt den String nach Zeichen. |
| [Split](./split/)(char_t, int32_t, StringSplitOptions) const | Teilt den String nach Zeichen. |
| [Split](./split/)(char_t, char_t, StringSplitOptions) const | Teilt den String nach einem von zwei Zeichen. |
| [Split](./split/)(const ArrayPtr\<char_t\>\&, StringSplitOptions) const | Teilt den String nach einem der angegebenen Zeichen. |
| [Split](./split/)(const ArrayPtr\<char_t\>\&, int32_t, StringSplitOptions) const | Teilt den String nach einem der angegebenen Zeichen. |
| [Split](./split/)(const String\&, StringSplitOptions) const | Teilt den String nach Teilstring. |
| [Split](./split/)(const String\&, int, StringSplitOptions) const | Teilt den String nach Teilstring. |
| [Split](./split/)(const ArrayPtr\<String\>\&, StringSplitOptions) const | Teilt den String nach Teilstring. |
| [Split](./split/)(const ArrayPtr\<String\>\&, int, StringSplitOptions) const | Teilt den String nach Teilstring. Derzeit werden nur Trennzeichen‑Arrays mit null oder einem Element unterstützt. |
| [StartsWith](./startswith/)(const String\&) const | Prüft, ob der String mit dem angegebenen Teilstring beginnt. |
| [StartsWith](./startswith/)(const String\&, System::StringComparison) const | Prüft, ob der String mit dem angegebenen Teilstring beginnt. |
| [StartsWith](./startswith/)(const String\&, bool, const SharedPtr\<System::Globalization::CultureInfo\>\&) const | Prüft, ob der String mit dem angegebenen Teilstring beginnt. |
| [String](./string/)() | Standardkonstruktor. Erstellt ein String‑Objekt, das als null betrachtet wird. |
| [String](./string/)(T\&, typename std::enable_if\<IsStringLiteral\<T, char16_t\>::value\>::type *) | Konstruiert einen String basierend auf einem String‑Literal. Betrachtet das Literal als nullterminierten String und berechnet die Ziel‑String‑Länge anhand der Literalgröße. |
| [String](./string/)(const T\&, typename std::enable_if\<IsStringPointer\<T, char16_t\>::value\>::type *) | Konstruiert einen String basierend auf einem Zeiger auf eine Zeichenkette. Behandelt die referenzierte Zeichenkette als nullterminiert und berechnet die Länge des Ziel-Strings anhand des Nullzeichens. |
| explicit [String](./string/)(T\&, typename std::enable_if\<IsStringLiteral\<T, char\>::value\>::type *) | Konstruiert einen String basierend auf einem String-Literal. Betrachtet das Literal als nullterminierten String in UTF‑8 und berechnet die Zielstringlänge anhand der Literalgröße. |
| explicit [String](./string/)(const T\&, typename std::enable_if\<IsStringPointer\<T, char\>::value\>::type *) | Konstruiert einen String basierend auf einem Zeiger auf eine Zeichenkette. Behandelt die referenzierte Zeichenkette als nullterminiert in UTF‑8 und berechnet die Zielstringlänge anhand des Nullzeichens. |
| [String](./string/)(const char16_t *, int) | Konstruiert einen String aus einem Zeiger auf eine Zeichenkette und einer expliziten Länge. |
| [String](./string/)(const ReadOnlySpan\<char16_t\>\&) | Initialisiert eine neue Instanz der [System.String](./)-Klasse mit den im angegebenen schreibgeschützten Span angegebenen Unicode‑Zeichen. |
| [String](./string/)(const char *, int) | Konstruiert einen String aus einem Zeiger auf eine Zeichenkette und einer expliziten Länge. |
| [String](./string/)(const char16_t *, int, int) | Konstruiert einen String aus einem Zeiger auf eine Zeichenkette ab einer Startposition unter Verwendung einer Länge. |
| explicit [String](./string/)(const char16_t, int) | Fill‑Konstruktor. |
| [String](./string/)(const T\&, typename std::enable_if\<std::is_same\<T, std::nullptr_t\>::value\>::type *) | Nullptr‑Konstruktor. Als Template deklariert, um Prioritäten gegenüber anderen Template‑Konstruktoren aufzulösen. |
| explicit [String](./string/)(T\&, typename std::enable_if\<IsStringLiteral\<T, wchar_t\>::value\>::type *) | Konstruiert einen String basierend auf einem Wide‑String‑Literal. Betrachtet das Literal als nullterminierten String und berechnet die Zielstringlänge anhand der Literalgröße. Die Konvertierung von wchar_t ist auf einigen Plattformen zeitaufwendig, daher sind implizite Konvertierungen nicht erlaubt. |
| explicit [String](./string/)(const T\&, typename std::enable_if\<IsStringPointer\<T, wchar_t\>::value\>::type *) | Konstruiert einen String basierend auf einem Zeiger auf einen Wide‑Character‑String. Behandelt die referenzierte Zeichenkette als nullterminiert und berechnet die Zielstringlänge anhand des Nullzeichens. Die Konvertierung von wchar_t ist auf einigen Plattformen zeitaufwendig, daher sind implizite Konvertierungen nicht erlaubt. |
| explicit [String](./string/)(const wchar_t *, int) | Konstruiert einen String aus einem Zeiger auf einen Wide‑Character‑String und einer expliziten Länge. Die Konvertierung von wchar_t ist auf einigen Plattformen zeitaufwendig, daher sind implizite Konvertierungen nicht erlaubt. |
| explicit [String](./string/)(const wchar_t, int) | Fill‑Konstruktor. Die Konvertierung von wchar_t ist auf einigen Plattformen zeitaufwendig, daher sind implizite Konvertierungen nicht erlaubt. |
| [String](./string/)(const String\&) | Kopierkonstruktor. |
| [String](./string/)(String\&&) | Move‑Konstruktor. |
| [String](./string/)(const ArrayPtr\<char16_t\>\&) | Konvertiert ein ganzes Zeichenarray in einen String. |
| [String](./string/)(const ArrayPtr\<char16_t\>\&, int, int) | Konvertiert einen Teilbereich eines Zeichenarrays in einen String. Wenn die Parameter außerhalb der Arraygrenzen liegen, wird ein leerer String erstellt. |
| explicit [String](./string/)(const codeporting_icu::UnicodeString\&) | Wickelt UnicodeString in [String](./) ein. |
| explicit [String](./string/)(codeporting_icu::UnicodeString\&&) | Move‑Konstruktor. |
| explicit [String](./string/)(const std::wstring\&) | Erstellt ein [String](./) aus einer Wide-String. |
| explicit [String](./string/)(const std::u16string\&) | Erstellt ein [String](./) aus einer UTF-16-Zeichenkette. |
| explicit [String](./string/)(const std::string\&) | Erstellt ein [String](./) aus einem std::string, das im UTF‑8‑Format vorliegt. |
| explicit [String](./string/)(const std::u32string\&) | Erstellt ein [String](./) aus einem std::u32string. |
| [Substring](./substring/)(int32_t) const | Extrahiert einen Teilstring. |
| [Substring](./substring/)(int32_t, int32_t) const | Extrahiert einen Teilstring. |
| [ToAsciiString](./toasciistring/)() const | Konvertiert einen String in std::string. Verwendet ASCII‑Kodierung. |
| [ToByteArray](./tobytearray/)(int32_t, int32_t, bool) const | Konvertiert einen String oder Teilstring in ein Byte‑Array. |
| [ToCharArray](./tochararray/)(int32_t, int32_t) const | Konvertiert einen String oder Teilstring in ein Zeichen‑Array. |
| [ToLower](./tolower/)() const | Konvertiert alle Zeichen des Strings in Kleinbuchstaben. |
| [ToLower](./tolower/)(const SharedPtr\<System::Globalization::CultureInfo\>\&) const | Konvertiert alle Zeichen des Strings in Kleinbuchstaben unter Verwendung einer spezifischen Kultur. |
| [ToLowerInvariant](./tolowerinvariant/)() const | Konvertiert alle Zeichen des Strings in Kleinbuchstaben unter Verwendung der invarianten Kultur. |
| [ToString](./tostring/)() const | Wrapper für die Handhabung der [String](./)-Klasse in Kontexten, in denen [ToString()](./tostring/) für Werttyp‑Objekte aufgerufen wird. |
| [ToString](./tostring/)(const SharedPtr\<IFormatProvider\>\&) const | Wrapper für die Handhabung der [String](./)-Klasse in Kontexten, in denen [ToString()](./tostring/) für Werttyp‑Objekte aufgerufen wird. |
| [ToU16Str](./tou16str/)() const | Konvertiert Zeichenkette zu std::u16string. |
| [ToU32Str](./tou32str/)() const | Konvertiert Zeichenkette zu std::u32string. |
| [ToUpper](./toupper/)() const | Konvertiert alle Zeichen der Zeichenkette in Großbuchstaben. |
| [ToUpper](./toupper/)(const SharedPtr\<System::Globalization::CultureInfo\>\&) const | Konvertiert alle Zeichen der Zeichenkette in Großbuchstaben unter Verwendung einer spezifischen Kultur. |
| [ToUpperInvariant](./toupperinvariant/)() const | Konvertiert alle Zeichen der Zeichenkette in Großbuchstaben unter Verwendung einer invarianten Kultur. |
| [ToUtf8String](./toutf8string/)() const | Konvertiert Zeichenkette zu std::string. Verwendet UTF-8-Kodierung. |
| [ToWCS](./towcs/)() const | Konvertiert Zeichenkette zu std::wstring. |
| [Trim](./trim/)() const | Entfernt alle Leerzeichenzeichen sowohl am Anfang als auch am Ende der Zeichenkette. |
| [Trim](./trim/)(char_t) const | Entfernt alle Vorkommen des übergebenen Zeichens sowohl am Anfang als auch am Ende der Zeichenkette. |
| [Trim](./trim/)(const String\&) const | Entfernt alle Vorkommen der übergebenen Zeichen sowohl am Anfang als auch am Ende der Zeichenkette. |
| [Trim](./trim/)(const ArrayPtr\<char_t\>\&) const | Entfernt alle Vorkommen der übergebenen Zeichen sowohl am Anfang als auch am Ende der Zeichenkette. |
| [TrimEnd](./trimend/)() const | Entfernt alle Leerzeichenzeichen am Ende der Zeichenkette. |
| [TrimEnd](./trimend/)(char_t) const | Entfernt alle Vorkommen des übergebenen Zeichens am Ende der Zeichenkette. |
| [TrimEnd](./trimend/)(const String\&) const | Entfernt alle Vorkommen der übergebenen Zeichen am Ende der Zeichenkette. |
| [TrimEnd](./trimend/)(const ArrayPtr\<char_t\>\&) const | Entfernt alle Vorkommen der übergebenen Zeichen am Ende der Zeichenkette. |
| [TrimStart](./trimstart/)() const | Entfernt alle Leerzeichenzeichen am Anfang der Zeichenkette. |
| [TrimStart](./trimstart/)(char_t) const | Entfernt alle Vorkommen des übergebenen Zeichens am Anfang der Zeichenkette. |
| [TrimStart](./trimstart/)(const String\&) const | Entfernt alle Vorkommen der übergebenen Zeichen am Anfang der Zeichenkette. |
| [TrimStart](./trimstart/)(const ArrayPtr\<char_t\>\&) const | Entfernt alle Vorkommen der übergebenen Zeichen am Anfang der Zeichenkette. |
| [u_str](./u_str/)() const | Gibt einen ICU-ähnlichen nullterminierten Puffer zurück. Kann die Zeichenkette neu allokieren. |
| [~String](./~string/)() | Destruktor. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static [Empty](./empty/) | Leere Zeichenkette. |
| static [Null](./null/) | Null-Zeichenkette. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [reverse_iterator](./reverse_iterator/) | Reverse-Iterator-Typ. |
## Hinweise



```cpp
#include "system/string.h"
#include <iostream>

int main()
{
  // Erstelle eine Zeichenkette aus dem Array von Zeichen und gib sie aus.
  const auto chars = {u'h', u'e', u'l', u'l', u'o'};
  const System::String string1(chars);
  std::cout << string1 << std::endl;

  // Erstelle eine Zeichenkette aus dem Array von Bytes und gib sie aus.
  const uint8_t bytes[] = {0x77, 0x6f, 0x72, 0x6c, 0x64, 0x0};
  const auto string2 = System::String::FromUtf8(bytes);
  std::cout << string2 << std::endl;

  // Schneide die untenstehende Zeichenkette zu und gib sie aus.
  const System::String string3(u"   This string contains whitespaces in the beginning and at the end.   ");
  std::cout << '"' << string3.Trim() << '"' << std::endl;

  // Gib die Anzahl der Wörter im . aus.
  std::cout << "Number of words: " << string3.Trim().Split(' ')->get_Length() << std::endl;

  return 0;
}
/*
This code example produces the following output:
hello
world
"This string contains whitespaces in the beginning and at the end."
Number of words: 11
*/
```

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
