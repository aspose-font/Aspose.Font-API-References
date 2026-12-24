---
title: "System::ReadOnlySpan Klasse"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font für C++"
description: "System::ReadOnlySpan Klasse. Weiterleitung zur Verwendung innerhalb der Span-Klasse in C++."
type: docs
weight: 6100
url: /de/cpp/system/readonlyspan/
---
## ReadOnlySpan class


Weiterleitung zur Verwendung innerhalb der [Span](../span/) Klasse.

```cpp
template<typename T>class ReadOnlySpan : public System::Details::SpanCore<const T, ReadOnlySpan<T>, Span<T>>
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Elemente im Span. Diese Klasse bietet eine typensichere Möglichkeit, mit zusammenhängenden Sequenzen von Objekten schreibgeschützt zu arbeiten. Sie kann verwendet werden, um Arrays, Stack-Arrays oder rohe Zeiger zu umschließen, während die Grenzprüfung beibehalten wird. Der [ReadOnlySpan](./) besitzt den Speicher, auf den er zeigt, nicht – er ist lediglich eine Ansicht auf bestehenden Speicher. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ReadOnlySpan](./readonlyspan/)() | Konstruiert einen leeren schreibgeschützten Span. |
| [ReadOnlySpan](./readonlyspan/)(const Span\<T\>\&) | Konstruiert einen schreibgeschützten Span aus einem regulären Span. |
| [ReadOnlySpan](./readonlyspan/)(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) | Konstruiert einen schreibgeschützten Span aus einem Zeichenkettenliteral. |
| static [to_ReadOnlySpan](./to_readonlyspan/)(const typename BaseType::ArrayPtrT\&) | Konvertiert ein Array in einen [ReadOnlySpan](./). |
## Hinweise


Stellt einen schreibgeschützten zusammenhängenden Bereich beliebigen Speichers dar.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
