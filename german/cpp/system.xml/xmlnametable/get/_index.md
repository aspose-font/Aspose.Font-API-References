---
title: "System::Xml::XmlNameTable::Get Methode"
linktitle: "Get"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlNameTable::Get Methode. Wenn sie in einer abgeleiteten Klasse überschrieben wird, erhält sie die atomisierte Zeichenkette, die dieselben Zeichen wie der angegebene Zeichenbereich im übergebenen Array in C++ enthält."
type: docs
weight: 200
url: /de/cpp/system.xml/xmlnametable/get/
---
## XmlNameTable::Get(const ArrayPtr\<char16_t\>\&, int32_t, int32_t) method


Wenn in einer abgeleiteten Klasse überschrieben, wird die atomisierte Zeichenkette zurückgegeben, die dieselben Zeichen wie der angegebene Zeichenbereich im gegebenen Array enthält.

```cpp
virtual const String & System::Xml::XmlNameTable::Get(const ArrayPtr<char16_t> &array, int32_t offset, int32_t length)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Array | const ArrayPtr\<char16_t\>\& | Das Zeichenarray, das den nachzuschlagenden Namen enthält. |
| Versatz | int32_t | Der nullbasierte Index im Array, der das erste Zeichen des Namens angibt. |
| Länge | int32_t | Die Anzahl der Zeichen im Namen. |

### ReturnValue

Die atomisierte Zeichenkette oder **nullptr**, falls die Zeichenkette noch nicht atomisiert wurde. Wenn **length** null ist, wird [String::Empty](../../../system/string/empty/) zurückgegeben.

## Siehe auch

* Class [String](../../../system/string/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlNameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlNameTable::Get(const String\&) method


Wenn in einer abgeleiteten Klasse überschrieben, wird die atomisierte Zeichenkette zurückgegeben, die denselben Wert wie die angegebene Zeichenkette enthält.

```cpp
virtual const String & System::Xml::XmlNameTable::Get(const String &array)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Array | const String\& | Der nachzuschlagende Name. |

### ReturnValue

Die atomisierte Zeichenkette oder **nullptr**, falls die Zeichenkette noch nicht atomisiert wurde.

## Siehe auch

* Class [String](../../../system/string/)
* Class [XmlNameTable](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
