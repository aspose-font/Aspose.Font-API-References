---
title: "System::ObjectExt Klasse"
linktitle: "ObjectExt"
second_title: "Aspose.Font für C++"
description: "System::ObjectExt Klasse. Stellt statische Methoden bereit, die C#‑Object‑Methoden nachahmen, die für Nicht‑Object‑C++‑Typen (Zeichenketten, Zahlen usw.) aufgerufen werden. Dies ist ein statischer Typ ohne Instanzdienste. Sie sollten unter keinen Umständen Instanzen davon in C++ erzeugen."
type: docs
weight: 5500
url: /de/cpp/system/objectext/
---
## ObjectExt class


Stellt statische Methoden bereit, die C#‑[Object](../object/)-Methoden nachahmen, die für Nicht‑Object‑C++‑Typen (Zeichenketten, Zahlen usw.) aufgerufen werden. Dies ist ein statischer Typ ohne Instanzdienste. Sie sollten unter keinen Umständen Instanzen davon erzeugen.

```cpp
class ObjectExt : public System::ObjectType
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [ArrayInitializerCast](./arrayinitializercast/)(From ...) | Konvertiert grundlegende Array‑Werte (was C# implizit tut, C++ jedoch anscheinend nicht). |
| static [Box](./box/)(const T\&) | Boxt Werttypen für die Konvertierung zu [Object](../object/). Implementierung für Aufzählungstypen. |
| static [Box](./box/)(const T\&) | Boxt Werttypen für die Konvertierung zu [Object](../object/). Implementierung für Nicht‑Aufzählungstypen. |
| static [Box](./box/)(const T\&) | Boxt [Nullable](../nullable/)-Typen für die Konvertierung zu [Object](../object/). |
| static [Box](./box/)(const String\&) | Boxt Zeichenkettenwerte. |
| static [BoxEnum](./boxenum/)(T) | Boxen-Enum-Typen, die als [Object](../object/) propagiert werden. |
| static [CastToIList](./casttoilist/)(const SmartPtr\<Object\>\&) |  |
| static [Coalesce](./coalesce/)(T0, T1) | Implementierung der Übersetzung des '??'-Operators für nicht-nullbare Typen. |
| static [Coalesce](./coalesce/)(System::Nullable\<T0\>, T1) | Implementierung der Übersetzung des '??'-Operators für nullable Typen. |
| static [CoalesceAssign](./coalesceassign/)(T0\&, T1) | Implementierung der Übersetzung des '??='-Operators. |
| static [CoalesceInternal](./coalesceinternal/)(RT1, F) | Implementierung der Übersetzung des '??'-Operators für nicht-nullbare Typen. Überladung für den Fall, dass RT2 in RT1 konvertierbar ist. |
| static [CoalesceVoid](./coalescevoid/)(T0, T1) | Implementierung des '??'-Operators für den Fall, dass der rechte Teil void zurückgibt (wirft er zum Beispiel). |
| static [Equals](./equals/)(const T\&, const T2\&) |  |
| static [Equals](./equals/)(const T\&, const T2\&) | Substitution für C#-Aufrufe von [Object.Equals](../object/equals/), die für jeden Typ in C++ funktionieren. Überladung für Smart-Pointer-Typen. |
| static [Equals](./equals/)(T, const T2\&) | Substitution für C#-Aufrufe von [Object.Equals](../object/equals/), die für jeden Typ in C++ funktionieren. Überladung für Strukturtypen. |
| static [Equals](./equals/)(const T\&, const T2\&) | Substitution für C#-Aufrufe von [Object.Equals](../object/equals/), die für jeden Typ in C++ funktionieren. Überladung für Skalartypen. |
| static [Equals](./equals/)(const char_t(&), String) | Substitution für C#-Aufrufe von [Object.Equals](../object/equals/), die für jeden Typ in C++ funktionieren. Überladung für String-Literale mit String-Vergleich. |
| static [Equals](./equals/)(const System::String\&, const System::String\&) | [Object.Equals](../object/equals/) für [System.String](../string/). |
| static [Equals](./equals/)(const float\&, const float\&) | Emuliert den C#‑artigen Gleitkommavergleich, bei dem zwei NaNs als gleich betrachtet werden, obwohl nach IEC 60559:1989 NaN zu keinem Wert, einschließlich NaN, gleich ist. |
| static [Equals](./equals/)(const double\&, const double\&) | Emuliert den C#‑artigen Gleitkommavergleich, bei dem zwei NaNs als gleich betrachtet werden, obwohl nach IEC 60559:1989 NaN zu keinem Wert, einschließlich NaN, gleich ist. |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [ExplicitCastToObject](./explicitcasttoobject/)(const T\&) |  |
| static [GetHashCode](./gethashcode/)(const T\&) | Implementiert Aufrufe von [GetHashCode()](./gethashcode/); funktioniert sowohl für Unterklassen von [Object](../object/) als auch für nicht verwandte Typen. |
| static [Is](./is/)(const T\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für boxbare (Wert-)Typen, die genau das sind. |
| static [Is](./is/)(const U\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Zeigertypen, optimiert für 'final'-Klassen. |
| static [Is](./is/)(const U\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Zeigertypen. |
| static [Is](./is/)(const Object\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Werttypen. |
| static [Is](./is/)(const Object\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für nicht konvertierbare Typen. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Zeigertypen. |
| static [Is](./is/)(const ExceptionWrapper\<U\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Ausnahme-Wrapper-Typen. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für nullable Typen. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für boxbare Typen mit definiertem ==-Operator. |
| static [Is](./is/)(const SmartPtr\<Object\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für boxbare Typen ohne definierten ==-Operator. |
| static [Is](./is/)(const SmartPtr\<V\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Werttypen, die zu Schnittstellen geboxt werden. |
| static [Is](./is/)(const SmartPtr\<U\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Enum-Typen. |
| static [Is](./is/)(const WeakPtr\<U\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Enum-Typen gegenüber schwachen Zeigern. |
| static [Is](./is/)(const Nullable\<U\>\&) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für den [Nullable](../nullable/)-Typ. |
| static [Is](./is/)(const char16_t *) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für String-Literal. |
| static [Is](./is/)(int32_t) | Implementiert die Übersetzung des 'is'-Operators. Spezialisierung für Integer-Literal. |
| static [IsBoxedValue](./isboxedvalue/)(const SmartPtr\<Object\>\&) | Prüft, ob das Objekt ein gepackter Wert ist. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | Konvertiert [Object](../object/) zu einem unbekannten Typ und behandelt sowohl Smart-Pointer-Typen als auch bpxed-Wert-Situationen. |
| static [ObjectToUnknown](./objecttounknown/)(SmartPtr\<Object\>) | Konvertiert [Object](../object/) zu einem unbekannten Typ und behandelt sowohl Smart-Pointer-Typen als auch gepackte Werte. |
| static [ToString](./tostring/)(const char_t *) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(const Nullable\<T\>\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(const T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(const T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(T\&&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(const T\&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [ToString](./tostring/)(T\&&) | Ersatz für die C#-ToString-Methode, um mit jedem C++-Typ zu funktionieren. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Entpackt Werttypen nach der Konvertierung zu [Object](../object/). Implementierung für Enum-Typen. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Entpackt Werttypen nach der Konvertierung zu [Object](../object/). Implementierung für Nicht-Enum- und Nicht-Nullable-Typen. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Entpackt Werttypen nach der Konvertierung zu [Object](../object/). Implementierung für Nicht-Enum- und Nicht-Nullable-Typen. |
| static [Unbox](./unbox/)(E) | Entpackt Enum-Typen zu Integer. |
| static [Unbox](./unbox/)(E) | Konvertiert Enum-Typen. |
| static [Unbox](./unbox/)(const SmartPtr\<Object\>\&) | Entpackt String-Werte. |
| static [UnboxStringSafe](./unboxstringsafe/)(const SmartPtr\<Object\>\&) | Entpackt String aus gepacktem Wert. |
| static [UnboxToNullable](./unboxtonullable/)(const SmartPtr\<Object\>\&, bool) | Entpackt Objekt zu Nullable-Typ. |
| static [UnknownIsNull](./unknownisnull/)(T) | Prüft, ob ein Objekt unbekannten Typs nullptr ist. Überladung für nicht-skalare Typen. |
| static [UnknownIsNull](./unknownisnull/)(T) | Prüft, ob ein Objekt unbekannten Typs nullptr ist. Überladung für skalare Typen. |
| static [UnknownToObject](./unknowntoobject/)(T) | Konvertiert unbekannten Typ zu [Object](../object/), wobei sowohl Smart-Pointer-Typen als auch Werttyp-Situationen behandelt werden. |
| static [UnknownToObject](./unknowntoobject/)(const T\&) | Konvertiert unbekannten Typ zu [Object](../object/), wobei sowohl Smart-Pointer-Typen als auch Werttyp-Situationen behandelt werden. |
## Siehe auch

* Class [ObjectType](../objecttype/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
