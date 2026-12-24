---
title: "System::Console Klasse"
linktitle: "Konsole"
second_title: "Aspose.Font für C++"
description: "System::Console Klasse. Stellt Methoden zum Ausgeben von Daten in den Standardausgabestream bereit. Es handelt sich um einen statischen Typ ohne Instanzdienste. Sie sollten unter keinen Umständen Instanzen davon in C++ erzeugen."
type: docs
weight: 1600
url: /de/cpp/system/console/
---
## Console class


Bietet Methoden zum Ausgeben von Daten in den Standardausgabestream. Dies ist ein statischer Typ ohne Instanzdienste. Sie sollten unter keinen Umständen Instanzen davon erstellen.

```cpp
class Console
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [Beep](./beep/)() | NICHT IMPLEMENTIERT. |
| static [get_Error](./get_error/)() | Gibt einen Shared Pointer zurück, der auf das Objekt zeigt, das den Standardfehlerstream darstellt. |
| static [get_In](./get_in/)() | Gibt einen Shared Pointer zurück, der auf das Objekt zeigt, das den Standardeingabestream darstellt. |
| static [get_Out](./get_out/)() | Gibt einen Shared Pointer zurück, der auf das Objekt zeigt, das den Standardausgabestream darstellt. |
| static [Mute](./mute/)(bool) | Stummschalten oder Aufheben der Stummschaltung des Standardausgabestreams. |
| static [ReadKey](./readkey/)() | NICHT IMPLEMENTIERT. |
| static [set_Title](./set_title/)(const String\&) | Setzt die Fensterbeschriftung der Konsole. |
| static [SetError](./seterror/)(const SharedPtr\<System::IO::TextWriter\>\&) | Weist das angegebene Objekt der Error‑Eigenschaft der Klasse zu. |
| static [SetIn](./setin/)(const SharedPtr\<System::IO::TextReader\>\&) | Setzt die In‑Eigenschaft auf das angegebene TextReader‑Objekt. |
| static [SetOut](./setout/)(const SharedPtr\<System::IO::TextWriter\>\&) | Weist das angegebene Objekt der Out‑Eigenschaft der Klasse zu. |
| static [Write](./write/)(const SharedPtr\<T\>\&) | Gibt die String‑Repräsentation des angegebenen Objekts in den Standardausgabestream aus. |
| static [Write](./write/)(bool) | Gibt die String‑Repräsentation des bool‑Werts in den Standardausgabestream aus. |
| static [Write](./write/)(char_t) | Gibt den angegebenen Zeichenwert in den Standardausgabestream aus. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&) | Gibt die String‑Repräsentation des angegebenen Zeichen-Arrays in den Standardausgabestream aus. |
| static [Write](./write/)(const Decimal\&) | Gibt die String‑Repräsentation des [Decimal](../decimal/)-Werts in den Standardausgabestream aus. |
| static [Write](./write/)(double) | Gibt die String‑Repräsentation des double‑Präzisions‑Gleitkommawerts in den Standardausgabestream aus. |
| static [Write](./write/)(float) | Gibt die String‑Repräsentation des single‑Präzisions‑Gleitkommawerts in den Standardausgabestream aus. |
| static [Write](./write/)(int32_t) | Gibt die String‑Repräsentation des 32‑Bit‑Ganzzahlwerts in den Standardausgabestream aus. |
| static [Write](./write/)(int64_t) | Gibt die String‑Repräsentation des 64‑Bit‑Ganzzahlwerts in den Standardausgabestream aus. |
| static [Write](./write/)(const String\&) | Gibt das angegebene String‑Objekt in den Standardausgabestream aus. |
| static [Write](./write/)(const char_t *) | Gibt den angegebenen C‑String in den Standardausgabestream aus. |
| static [Write](./write/)(const TypeInfo\&) | Gibt die String‑Repräsentation des [TypeInfo](../typeinfo/)-Werts in den Standardausgabestream aus. |
| static [Write](./write/)(uint32_t) | Gibt die Zeichenkettenrepräsentation des unsigned 32‑Bit‑Integer‑Werts an den Standardausgabestream aus. |
| static [Write](./write/)(uint64_t) | Gibt die Zeichenkettenrepräsentation des unsigned 64‑Bit‑Integer‑Werts an den Standardausgabestream aus. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) | Gibt die Zeichenkettenrepräsentation des angegebenen Bereichs des angegebenen Zeichenarray an den Standardausgabestream aus. |
| static [Write](./write/)(const String\&, Args\&&...) | Gibt die Zeichenkettenrepräsentation der angegebenen Argumente, formatiert gemäß dem angegebenen Format, an den Standardausgabestream aus. |
| static [Write](./write/)(const char *) |  |
| static [WriteLine](./writeline/)() | Gibt den aktuellen Zeilenabschluss an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const SharedPtr\<T\>\&) | Gibt die Zeichenkettenrepräsentation des angegebenen Objekts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(bool) | Gibt die Zeichenkettenrepräsentation des bool‑Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(char_t) | Gibt den angegebenen Zeichenwert, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&) | Gibt die Zeichenkettenrepräsentation des angegebenen Zeichenarrays, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const Decimal\&) | Gibt die Zeichenkettenrepräsentation des [Decimal](../decimal/)-Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(double) | Gibt die Zeichenkettenrepräsentation des double‑Precision‑Gleitkommawerts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(float) | Gibt die Zeichenkettenrepräsentation des single‑Precision‑Gleitkommawerts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(int32_t) | Gibt die Zeichenkettenrepräsentation des 32‑Bit‑Integer‑Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(int64_t) | Gibt die Zeichenkettenrepräsentation des 64‑Bit‑Integer‑Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const String\&) | Gibt das angegebene Zeichenkettenobjekt, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const char_t *) | Gibt die angegebene C‑Zeichenkette, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const TypeInfo\&) | Gibt die Zeichenkettenrepräsentation des [TypeInfo](../typeinfo/)-Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(uint32_t) | Gibt die Zeichenkettenrepräsentation des unsigned 32‑Bit‑Integer‑Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(uint64_t) | Gibt die Zeichenkettenrepräsentation des unsigned 64‑Bit‑Integer‑Werts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&, int, int) | Gibt die Zeichenkettenrepräsentation des angegebenen Bereichs des angegebenen Zeichenarrays, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const Exception\&) | Gibt die Zeichenkettenrepräsentation des angegebenen [Exception](../exception/)-Objekts, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const String\&, Args\&&...) | Gibt die Zeichenkettenrepräsentation der angegebenen Argumente, formatiert gemäß dem angegebenen Format, gefolgt vom aktuellen Zeilenabschluss, an den Standardausgabestream aus. |
| static [WriteLine](./writeline/)(const char *) |  |
## Hinweise



```cpp
#include "system/console.h"
#include <array>

int main()
{
  using namespace System;

  // Gibt die Begrüßungsnachricht aus.
  Console::WriteLine(u"Hello, world!");

  // Erstelle eine Instanz der Klasse 'std::array'.
  std::array<int, 5> arr = {1, 2, 3, 4, 5};

  // Gib die Elemente des Arrays aus.
  for (auto el: arr)
  {
    Console::Write(u"{0} ", el);
  }
  Console::WriteLine();

  return 0;
}
/*
This code example produces the following output:
Hello, world!
1 2 3 4 5
*/
```

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
