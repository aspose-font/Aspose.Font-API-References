---
title: "System::Boolean-klass"
linktitle: "Boolesk"
second_title: "Aspose.Font för C++"
description: "System::Boolean-klass. Klass som innehåller statiska medlemmar av System.Boolean‑typen i .Net i C++."
type: docs
weight: 800
url: /sv/cpp/system/boolean/
---
## Boolean class


Klass som innehåller statiska medlemmar av [System.Boolean](./) .[Net](../../system.net/)‑typen.

```cpp
class Boolean
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [Parse](./parse/)(const String\&) | Konverterar den angivna strängen till ett värde av bool‑typ. |
| static [TryParse](./tryparse/)(const String\&, bool\&) | Konverterar den angivna strängen till ett värde av bool‑typ. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [FalseString](./falsestring/) | [String](../string/) representation av det booleska värdet 'false'. |
| static [TrueString](./truestring/) | [String](../string/) representation av det booleska värdet 'true'. |
## Anmärkningar



```cpp
#include <system/boolean.h>

using namespace System;

int main()
{
  // Skapa den booleska variabeln.
  bool isWeekend = false;

  // Analysera inmatningssträngen och skriv ut resultatet.
  if (Boolean::TryParse(u"True", isWeekend))
  {
    std::cout << "Is weekend: " << (isWeekend ? "Yes" : "No");
  }
  else
  {
    std::cerr << "Something went wrong" << std::endl;
  }

  return 0;
}
/*
This code example produces the following output:
Is weekend: Yes
*/
```

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
