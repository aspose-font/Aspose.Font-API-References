---
title: "System::Text::RegularExpressions Namensraum"
linktitle: "System::Text::RegularExpressions"
second_title: "Aspose.Font für C++"
description: "Wie man das System::Text::RegularExpressions‑Namespace in C++ verwendet."
type: docs
weight: 7900
url: /de/cpp/system.text.regularexpressions/
---



## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [Capture](./capture/) | Ergebnis einer einzelnen Subausdruck‑Übereinstimmung. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [CaptureCollection](./capturecollection/) | Liste der von einer einzelnen Erfassungsgruppe erfassten Captures. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [Group](./group/) | Ergebnis der von einer einzelnen Erfassungsgruppe durchgeführten Übereinstimmung. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [GroupCollection](./groupcollection/) | Liste der Erfassungsgruppen in einer einzelnen Übereinstimmung. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [GroupCollectionPtr](./groupcollectionptr/) | [Group](./group/) Sammlungszeiger. Dieser Typ ist ein Zeiger, um die Löschung anderer Objekte zu verwalten. Er sollte auf dem Stack alloziert und an Funktionen entweder per Wert oder per const‑Referenz übergeben werden. |
| [Match](./match/) | [Single](../system/single/) Übereinstimmung eines regulären Ausdrucks mit einem String. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [MatchCollection](./matchcollection/) | Sammlung von Übereinstimmungen, die durch wiederholtes Anwenden eines regulären Ausdrucks auf einen String entstehen. Objekte dieser Klasse sollten nur mittels der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [Regex](./regex/) | Regulärer Ausdruck, der einer C#-ähnlichen Syntax folgt. Objekte dieser Klasse dürfen nur über die Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
## Enums

| Aufzählung | Beschreibung |
| --- | --- |
| [RegexOptions](./regexoptions/) | Optionen für [Regex](./regex/). |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [CaptureCollectionPtr](./capturecollectionptr/) | Zeiger auf die Capture‑Sammlung. |
| [CapturePtr](./captureptr/) | Zeiger auf ein einzelnes Capture‑Objekt. |
| [GroupPtr](./groupptr/) | Zeiger auf eine Gruppe. |
| [MatchCollectionPtr](./matchcollectionptr/) | Zeiger auf die [Match](./match/)-Sammlung. |
| [MatchEvaluator](./matchevaluator/) | Delegattyp zur Auswertung des Matches. |
| [MatchPtr](./matchptr/) | Zeiger auf [Match](./match/). |
| [RegexPtr](./regexptr/) | Zeiger auf [Regex](./regex/). |
| [UStringPtr](./ustringptr/) | Gemeinsame UnicodeString, um Kopieren zu vermeiden. |
