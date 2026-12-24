---
title: "System::Text::RegularExpressions::Regex Klasse"
linktitle: "Regex"
second_title: "Aspose.Font für C++"
description: "System::Text::RegularExpressions::Regex Klasse. Regulärer Ausdruck, der einer C#-ähnlichen Syntax folgt. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 800
url: /de/cpp/system.text.regularexpressions/regex/
---
## Regex class


Regulärer Ausdruck, der einer C#-ähnlichen Syntax folgt. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class Regex : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [Escape](./escape/)(const String\&) | Escaped spezielle Zeichen, um einen String als Teil des Musters zu verwenden. |
| [get_MatchTimeout](./get_matchtimeout/)() | Ermittelt das Matching-Timeout. |
| [get_Options](./get_options/)() | Ermittelt die Regex-Optionen. |
| [get_RightToLeft](./get_righttoleft/)() | Prüft, ob das Matching im Rechts-nach-Links-Modus durchgeführt wird. |
| [IsMatch](./ismatch/)(const String\&, int) | Führt einen Regex-Abgleich gegen die Zeichenkette durch. |
| static [IsMatch](./ismatch/)(const String\&, const String\&, RegexOptions, TimeSpan, int) | Prüft, ob die Zeichenkette dem Muster entspricht. |
| [Match](./match/)(const String\&) | Führt einen Regex-Abgleich gegen die Zeichenkette durch. |
| [Match](./match/)(const String\&, int, int) | Führt einen Regex-Abgleich gegen die Zeichenkette durch. |
| static [Match](./match/)(const String\&, const String\&, RegexOptions, TimeSpan, int, int) | Vergleicht Zeichenkette und Muster. |
| [Matches](./matches/)(const String\&, int) | Ermittelt alle Treffer des Regex in der angegebenen Zeichenkette durch wiederholtes Matching. |
| static [Matches](./matches/)(const String\&, const String\&, RegexOptions, TimeSpan, int, int) | Ermittelt alle Treffer zwischen Zeichenkette und Muster. |
| [Regex](./regex/)() | Erstellt einen leeren regulären Ausdruck. |
| [Regex](./regex/)(const String\&) | Konstruktor. |
| [Regex](./regex/)(const String\&, RegexOptions) | Konstruktor. |
| [Regex](./regex/)(const String\&, RegexOptions, TimeSpan) | Konstruktor. |
| [Replace](./replace/)(const String\&, const String\&) | Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette. |
| [Replace](./replace/)(const String\&, const char_t *) | Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette. |
| static [Replace](./replace/)(const String\&, const char_t *, const char_t *) | Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette. |
| static [Replace](./replace/)(const String\&, const String\&, const char_t *) | Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette. |
| [Replace](./replace/)(const String\&, const MatchEvaluator\&) | Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten. |
| [Replace](./replace/)(const String\&, const MatchEvaluator\&, int) | Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten. |
| [Replace](./replace/)(const String\&, const MatchEvaluator\&, int, int) | Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten. |
| static [Replace](./replace/)(const String\&, const String\&, const MatchEvaluator\&, RegexOptions) | Ersetzt alle Treffer in der Zeichenkette durch vom Delegaten erzeugte Ersetzungszeichenketten (statische Funktion). |
| static [Replace](./replace/)(const String\&, const String\&, const String\&, RegexOptions) | Ersetzt alle Treffer des Regex in der Zeichenkette durch die Ersetzungszeichenkette. |
| [Replace](./replace/)(const String\&, const String\&, int) | Ersetzt Teilzeichenketten in der Zeichenkette. Nicht implementiert. |
| [Replace](./replace/)(const String\&, const String\&, int, int) | Ersetzt Teilzeichenketten in der Zeichenkette. Nicht implementiert. |
| static [Replace](./replace/)(const String\&, const String\&, const String\&) | Ersetzt Regex-Treffer. |
| static [Replace](./replace/)(const String\&, const String\&, const MatchEvaluator\&) | Ersetzt Regex-Treffer. |
| [Split](./split/)(const String\&) | Teilt die Zeichenkette anhand von Regex-Treffern. |
| [Split](./split/)(const String\&, int) | Teilt die Zeichenkette anhand von Regex-Treffern. |
| [Split](./split/)(const String\&, int, int) | Teilt eine Eingabezeichenkette bis zu einer angegebenen maximalen Anzahl von Malen in ein Array von Teilzeichenketten, an den Positionen, die durch einen im [Regex](./)-Konstruktor angegebenen regulären Ausdruck definiert sind. Die Suche nach dem regulären Ausdrucksmuster beginnt an einer angegebenen Zeichenposition in der Eingabezeichenkette. |
| static [Split](./split/)(const String\&, const String\&, RegexOptions, TimeSpan) | Teilt die Zeichenkette anhand von Regexp. |
| static [Split](./split/)(const String\&, const String\&, int, RegexOptions, TimeSpan) | Teilt die Zeichenkette anhand von Regexp. |
| [ToString](./tostring/)() const override | Konvertiert Regex in eine Zeichenkette. |
| static [Unescape](./unescape/)(const String\&) | Entfernt Escape-Zeichen von Sonderzeichen in der Zeichenkette, die als Teil des Musters verwendet werden. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| static [InfiniteMatchTimeout](./infinitematchtimeout/) | Spezieller Timeout-Wert, um das Abbrechen des Matchings durch Timeout zu deaktivieren. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Text::RegularExpressions](../)
* Library [Aspose.Font for C++](../../)
