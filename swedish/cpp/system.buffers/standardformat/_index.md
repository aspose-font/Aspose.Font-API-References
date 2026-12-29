---
title: "System::Buffers::StandardFormat class"
linktitle: "StandardFormat"
second_title: "Aspose.Font för C++"
description: "System::Buffers::StandardFormat klass. Representerar en standardformatsspecifikation med en valfri precision. Den omsluter en format-symbol (ett enda tecken, t.ex. ''D'', ''X'', ''O'' eller ''\\\\0'' för standardformatet) och en valfri precision i intervallet [0, 99]. Denna typ bör allokeras på stacken och skickas till funktioner som värde eller referens. Använd aldrig System::SmartPtr klass för att hantera objekt av denna typ i C++."
type: docs
weight: 1000
url: /sv/cpp/system.buffers/standardformat/
---
## StandardFormat class


Representerar en standardformatsspecifikation med en valfri precision. Den omsluter en format-symbol (ett enda tecken, t.ex. 'D', 'X', 'O' eller '\\0' för standardformatet) och en valfri precision i intervallet [0, 99]. Denna typ bör allokeras på stacken och skickas till funktioner som värde eller referens. Använd aldrig [System::SmartPtr](../../system/smartptr/) klass för att hantera objekt av denna typ.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Bestämmer om den aktuella instansen är lika med den angivna. |
| [get_Format](./get_format/)() const | Hämtar standardformatssymbolen. |
| [get_IsDefault](./get_isdefault/)() const | Bestämmer om denna instans representerar standardformatet. |
| [get_Precision](./get_precision/)() const | Hämtar precisionen (antalet siffror) för detta format, eller NoPrecision om ingen. |
| [GetHashCode](./gethashcode/)() const | Returnerar en hashkod för den aktuella [StandardFormat](./). |
| [StandardFormat](./standardformat/)() | Skapar ett standard [StandardFormat](./) som representerar standardformatet. |
| explicit [StandardFormat](./standardformat/)(char_t) | Skapar ett [StandardFormat](./) med den angivna format-symbolen och utan precision. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Skapar ett [StandardFormat](./) med den angivna format-symbolen och precision. |
| [ToString](./tostring/)() const | Returnerar en strängrepresentation av den aktuella [StandardFormat](./). Standardformat-instanser representeras som "default"; annars är representationen format-symbolen eventuellt följd av precisionen, t.ex. "X", "X4", "O". |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Symbolen som används för att representera standardformatet. En instans vars Format är lika med detta värde (och vars Precision är NoPrecision) anses vara standard. |
| static constexpr [NoPrecision](./noprecision/) | Det maximala precisionvärdet som kan anges. En precision med detta värde betyder "ingen explicit precision". |
## Se även

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
