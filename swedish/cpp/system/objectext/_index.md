---
title: "System::ObjectExt class"
linktitle: "ObjectExt"
second_title: "Aspose.Font för C++"
description: "System::ObjectExt class. Tillhandahåller statiska metoder som efterliknar C# Object-metoder som anropas för icke-Object C++-typer (strängar, tal, etc.). Detta är en statisk typ utan instans‑tjänster. Du bör aldrig skapa instanser av den på något sätt i C++."
type: docs
weight: 5500
url: /sv/cpp/system/objectext/
---
## ObjectExt class


Tillhandahåller statiska metoder som efterliknar C# [Object](../object/)-metoder som anropas för icke-Object C++-typer (strängar, tal, etc.). Detta är en statisk typ utan instans‑tjänster. Du bör aldrig skapa instanser av den på något sätt.

```cpp
class ObjectExt : public System::ObjectType
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| static [ArrayInitializerCast](./arrayinitializercast/)(From ...) | Konverterar grundläggande värden i en array (vilket C# gör implicit men C++ uppenbarligen inte gör). |
| static [Box](./box/)(const T\&) | Boxar värdetyper för konvertering till [Object](../object/). Implementation för enum-typer. |
| static [Box](./box/)(const T\&) | Boxar värdetyper för konvertering till [Object](../object/). Implementation för icke-enum-typer. |
| static [Box](./box/)(const T\&) | Boxar [Nullable](../nullable/) typer för konvertering till [Object](../object/). |
| static [Box](./box/)(const String\&) | Boxar strängvärden. |
| static [BoxEnum](./boxenum/)(T) | Boxar enum-typer för att spridas som [Object](../object/). |
| static [CastToIList](./casttoilist/)(const SmartPtr\<Object\>\&) |  |
| static [Coalesce](./coalesce/)(T0, T1) | Implementation av '??'-operatoröversättning för icke-nullbara typer. |
| static [Coalesce](./coalesce/)(System::Nullable\<T0\>, T1) | Implementation av '??'-operatoröversättning för nullable-typer. |
| static [CoalesceAssign](./coalesceassign/)(T0\&, T1) | Implementation av '??='-operatoröversättning. |
| static [CoalesceInternal](./coalesceinternal/)(RT1, F) | Implementation av '??'-operatoröversättning för icke-nullbara typer. Överlagring för fallet om RT2 är konverterbar till RT1. |
| static [CoalesceVoid](./coalescevoid/)(T0, T1) | Implementation av '??'-operator när högra delen returnerar void (den kastar till exempel). |
| static [Equals](./equals/)(const T\&, const T2\&) |  |
| static [Equals](./equals/)(const T\&, const T2\&) | Ersättning för C# [Object.Equals](../object/equals/)-anrop som fungerar för alla typer i C++. Överlagring för smarta pekartyper. |
| static [Equals](./equals/)(T, const T2\&) | Ersättning för C# [Object.Equals](../object/equals/)-anrop som fungerar för alla typer i C++. Överlagring för strukturella typer. |
| static [Equals](./equals/)(const T\&, const T2\&) | Ersättning för C# [Object.Equals](../object/equals/)-anrop som fungerar för alla typer i C++. Överlagring för skalära typer. |
| static [Equals](./equals/)(const char_t(&), String) | Ersättning för C# [Object.Equals](../object/equals/)-anrop som fungerar för alla typer i C++. Överlagring för strängliteral med strängjämförelse. |
| static [Equals](./equals/)(const System::String\&, const System::String\&) | [Object.Equals](../object/equals/) för [System.String](../string/). |
| static [Equals](./equals/)(const float\&, const float\&) | Emulerar C#-stil flyttalsjämförelse där två NaN‑värden betraktas som lika även om NaN enligt IEC 60559:1989 inte är lika med något värde, inklusive NaN. |
| static [Equals](./equals/)(const double\&, const double\&) | Emulerar C#-stil flyttalsjämförelse där två NaN‑värden betraktas som lika även om NaN enligt IEC 60559:1989 inte är lika med något värde, inklusive NaN. |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [GetHashCode](./gethashcode/)(const T\&) | Implementerar [GetHashCode()](./gethashcode/)-anrop; fungerar på både [Object](../object/)-underklasser och orelaterade typer. |
| static [Is](./is/)(const T\&) | Implementerar 'is'-operatoröversättning. Specialisering för boxbara (värde)typer, vilket exakt är vad de är. |
| static [Is](./is/)(const U\&) | Implementerar 'is'-operatoröversättning. Specialisering för pekartyper optimerade för 'final'-klasser. |
| static [Is](./is/)(const U\&) | Implementerar 'is'-operatoröversättning. Specialisering för pekartyper. |
| static [Is](./is/)(const Object\&) | Implementerar 'is'-operatoröversättning. Specialisering för värdetyper. |
| static [Is](./is/)(const Object\&) | Implementerar 'is'-operatoröversättning. Specialisering för icke-konverterbara typer. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | Implementerar 'is'-operatoröversättning. Specialisering för pekartyper. |
| static [Is](./is/)(const ExceptionWrapper\<U\>\&) | Implementerar 'is'-operatoröversättning. Specialisering för undantagsomslagstyper. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementerar 'is'-operatoröversättning. Specialisering för nullable-typer. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementerar 'is'-operatoröversättning. Specialisering för boxbara typer med ==-operator definierad. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementerar 'is'-operatoröversättning. Specialisering för boxbara typer utan definierad ==. |
| static [Is](./is/)(const SmartPtr\<V\>\&) | Implementerar översättning av 'is'-operatorn. Specialisering av värdetyper som är boxade till gränssnitt. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | Implementerar översättning av 'is'-operatorn. Specialisering för enum-typer. |
| static [Is](./is/)(const WeakPtr\<U\>\&) | Implementerar översättning av 'is'-operatorn. Specialisering för enum-typer kontra svaga pekare. |
| static [Is](./is/)(const Nullable\<U\>\&) | Implementerar översättning av 'is'-operatorn. Specialisering för [Nullable](../nullable/)-typen. |
| static [Is](./is/)(const char16_t *) | Implementerar översättning av 'is'-operatorn. Specialisering för strängliteral. |
| static [Is](./is/)(int32_t) | Implementerar översättning av 'is'-operatorn. Specialisering för heltalsliteral. |
| static [IsBoxedValue](./isboxedvalue/)(const SmartPtr\<Object\>\&) | Kontrollerar om objektet är ett boxat värde. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | Konverterar [Object](../object/) till okänd typ, hanterar både smart pekartyp och bpxed-värdesituationer. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | Konverterar [Object](../object/) till okänd typ, hanterar både smart pekartyp och boxade värdesituationer. |
| static [ToString](./tostring/)(const char_t *) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(const Nullable\<T\>\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(const T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(const T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(T\&&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(const T\&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [ToString](./tostring/)(T\&&) | Ersättning för C# ToString-metoden för att fungera på vilken C++-typ som helst. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Avboxar värdetyper efter konvertering till [Object](../object/). Implementation för enum-typer. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Avboxar värdetyper efter konvertering till [Object](../object/). Implementation för icke-enum- och icke-nullbara typer. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Avboxar värdetyper efter konvertering till [Object](../object/). Implementation för icke-enum- och icke-nullbara typer. |
| static [Unbox](./unbox/)(E) | Avboxar enum-typer till heltal. |
| static [Unbox](./unbox/)(E) | Konverterar enum-typer. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Avboxar strängvärden. |
| static [UnboxStringSafe](./unboxstringsafe/)(const SmartPtr\<Object\>\&) | Avboxar sträng från boxat värde. |
| static [UnboxToNullable](./unboxtonullable/)(const SmartPtr\<Object\>\&, bool) | Avboxar objekt till nullable-typ. |
| static [UnknownIsNull](./unknownisnull/)(T) | Kontrollerar om okänt typ-objekt är nullptr. Överlagring för icke-skalära typer. |
| static [UnknownIsNull](./unknownisnull/)(T) | Kontrollerar om okänt typ-objekt är nullptr. Överlagring för skalära typer. |
| static [UnknownToObject](./unknowntoobject/)(T) | Konverterar okänd typ till [Object](../object/), hanterar både smart pekartyp och värdetyp-situationer. |
| static [UnknownToObject](./unknowntoobject/)(const T\&) | Konverterar okänd typ till [Object](../object/), hanterar både smart pekartyp och värdetyp-situationer. |
## Se även

* Class [ObjectType](../objecttype/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
