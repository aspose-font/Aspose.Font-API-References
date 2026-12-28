---
title: "System::Text::StringBuilder-klass"
linktitle: "StringBuilder"
second_title: "Aspose.Font för C++"
description: "System::Text::StringBuilder-klass. Buffer för att samla sträng del för del. Denna typ kan allokeras antingen på stacken som värdetyp eller på heapen med hjälp av System::MakeObject()‑funktion. När objektet är allokerat, blanda aldrig ihop dessa två användningsfall: att ha SmartPtr‑pekare till stackallokerade objekt är strikt förbjudet i C++."
type: docs
weight: 2600
url: /sv/cpp/system.text/stringbuilder/
---
## StringBuilder class


[Buffer](../../system/buffer/) to accumulate string part by part. This type can be allocated either in stack as value type or in heap using [System::MakeObject()](../../system/makeobject/) function. Once the object is allocated, never mix up these two usecases: having [SmartPtr](../../system/smartptr/) pointers onto stack-allocated objects is strictly prohibited.

```cpp
class StringBuilder : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Append](./append/)(char_t) | Lägger till tecken till byggaren. |
| [Append](./append/)(char_t, int) | Lägger till tecken till byggaren. |
| [Append](./append/)(const ArrayPtr\<char_t\>\&) | Lägger till teckenarray till byggaren. |
| [Append](./append/)(const ArrayPtr\<char_t\>\&, int, int) | Lägger till del av teckenarray till byggaren. |
| [Append](./append/)(const String\&) | Lägger till sträng till byggaren. |
| [Append](./append/)(const String\&, int, int) | Lägger till strängdel till byggaren. |
| [Append](./append/)(const SharedPtr\<T\>\&) | Lägger till objektets strängrepresentation till byggaren. |
| [Append](./append/)(const SharedPtr\<StringBuilder\>\&) | Lägger till byggarens innehåll till byggaren. |
| [Append](./append/)(float) | Lägger till flyttal till byggaren. |
| [Append](./append/)(double) | Lägger till flyttal till byggaren. |
| [Append](./append/)(int) | Lägger till heltal till byggaren. |
| [Append](./append/)(T) | Lägger till aritmetiskt värde till byggaren. |
| [Append](./append/)(E) | Lägger till enumvärdets strängrepresentation till byggaren. |
| [AppendFormat](./appendformat/)(const String\&, const TArgs\&...) | Lägger till formaterad sträng till byggaren. |
| [AppendFormat](./appendformat/)(const SharedPtr\<IFormatProvider\>\&, const String\&, const TArgs\&...) | Lägger till formaterad sträng till byggaren. |
| [AppendLine](./appendline/)() | Lägger till radbrytningstecken till byggaren. |
| [AppendLine](./appendline/)(const String\&) | Lägger till sträng följt av radbrytningstecken till byggaren. |
| [Clear](./clear/)() | Tar bort alla tecken från byggaren. |
| [CopyTo](./copyto/)(int, System::ArrayPtr\<char_t\> const\&, int, int) | Kopierar byggarens data till befintliga arraypositioner. |
| [EnsureCapacity](./ensurecapacity/)(int32_t) | Säkerställer att kapaciteten för den här instansen av [System.Text.StringBuilder](./) är minst det angivna värdet. |
| [get_Capacity](./get_capacity/)() const | Hämtar aktuell kapacitet för string builder. |
| [get_Length](./get_length/)() const | Hämtar längden på strängen som för närvarande finns i builder. |
| [idx_get](./idx_get/)(int) const | Hämtar tecken på angiven position. |
| [idx_set](./idx_set/)(int, char_t) | Sätter tecken på angiven position. |
| [Insert](./insert/)(int, const String\&) | Infogar sträng i builder's fasta position. |
| [Insert](./insert/)(int32_t, const String\&, int32_t) | Infogar upprepad sträng i builder's fasta position. |
| [Insert](./insert/)(int, char_t) | Infogar tecken i builder's fasta position. |
| [Insert](./insert/)(int, const System::ArrayPtr\<char_t\>\&, int, int) | Infogar tecken i builder's fasta position. |
| [Insert](./insert/)(int, T) | Infogar värde i builder's fasta position. |
| [operator[]](./operator[]/)(int) const | Hämtar tecken på angiven position. |
| [Remove](./remove/)(int, int) | Tar bort fragment från builder. |
| [Replace](./replace/)(const String\&, const String\&) | Ersätter delsträng genom builder. |
| [Replace](./replace/)(const String\&, const String\&, int, int) | Ersätter delsträng genom builder's intervall. |
| [Replace](./replace/)(char_t, char_t) | Ersätter tecken genom builder. |
| [Replace](./replace/)(char_t, char_t, int, int) | Ersätter tecken genom builder's intervall. |
| [set_Capacity](./set_capacity/)(int) | Ställer in aktuell kapacitet för string builder. |
| [set_Length](./set_length/)(int) | Trunkates eller utökar string builder till angiven längd. |
| [StringBuilder](./stringbuilder/)() | Konstruktor. |
| [StringBuilder](./stringbuilder/)(int) | Konstruktor. |
| [StringBuilder](./stringbuilder/)(const String\&) | Konstruktor. |
| [StringBuilder](./stringbuilder/)(const String\&, int) | Konstruktor. |
| [StringBuilder](./stringbuilder/)(const String\&, int, int, int) | Konstruktor. |
| [ToString](./tostring/)() const override | Hämtar strängen som för närvarande finns i builder. |
| [ToString](./tostring/)(int, int) const | Hämtar delsträngen som för närvarande finns i builder. |
| [~StringBuilder](./~stringbuilder/)() | Destruktor. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
