---
title: "System::Reflection::BindingFlags enum"
linktitle: "BindingFlags"
second_title: "Aspose.Font för C++"
description: "System::Reflection::BindingFlags enum. Definierar medlemmar och typer för uppslagningslägen och bindningar i C++."
type: docs
weight: 1200
url: /sv/cpp/system.reflection/bindingflags/
---
## BindingFlags enum


Definierar medlemmar och typer för uppslagslägen och bindningar.

```cpp
enum class BindingFlags
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Default | 0 | Inga speciella alternativ. |
| IgnoreCase | 1 | Ignorera skiftlägeskänslighet i namn när du letar efter objekt. |
| DeclaredOnly | 2 | Sök endast efter medlemmar som deklarerats i typen och inte i basklasser. |
| Instance | 4 | Titta igenom instansmedlemmar. |
| Static | 8 | Titta igenom statiska medlemmar. |
| Public | 16 | Titta igenom offentliga medlemmar. |
| NonPublic | 32 | Titta igenom icke‑offentliga medlemmar. |
| FlattenHierarchy | 64 | Titta igenom bas-typens offentliga och skyddade statiska medlemmar. |
| InvokeMethod | 256 | Anropar metod. |
| CreateInstance | 512 | Skapar en reflekterad typinstans. |
| GetField | 1024 | Hämtar fältvärde. |
| SetField | 2048 | Sätter fältvärde. |
| GetProperty | 4096 | Hämtar egenskapsvärde. |
| SetProperty | 8192 | Sätter egenskapsvärde. |
| PutDispProperty | 16384 | Sätter COM-egenskap. |
| PutRefDispProperty | 32768 | Sätter COM-referensegenskap. |
| ExactBinding | 65536 | Typbindning måste vara exakt, utan några typändringar. |
| SuppressChangeType | 131072 | Stöds inte. |
| OptionalParamBinding | 262144 | Väljer överlagring baserat på antal argument. |
| IgnoreReturn | 16777216 | Ignorerar COM interop-returvärde. |

## Se även

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
