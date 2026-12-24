---
title: "System::Reflection::ParameterInfo class"
linktitle: "ParameterInfo"
second_title: "Aspose.Font für C++"
description: "System::Reflection::ParameterInfo class. Erkennt die Attribute eines Parameters und bietet Zugriff auf Parameter-Metadaten. Objekte dieser Klasse sollten nur mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr-Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben in C++."
type: docs
weight: 1000
url: /de/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Erkennt die Attribute eines Parameters und bietet Zugriff auf Parameter-Metadaten. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/)-Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class ParameterInfo : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Gibt den Standardwert des Parameters zurück. |
| [get_IsIn](./get_isin/)() const | Gibt einen Wert zurück, der angibt, ob dies ein Eingabeparameter ist. |
| [get_IsOptional](./get_isoptional/)() const | Gibt einen Wert zurück, der angibt, ob dieser Parameter optional ist. |
| [get_IsOut](./get_isout/)() const | Gibt einen Wert zurück, der angibt, ob dies ein Ausgabeparameter ist. |
| [get_IsRetval](./get_isretval/)() const | Gibt einen Wert zurück, der angibt, ob dies ein Retval-Parameter ist. |
| [get_Name](./get_name/)() const | Gibt den Namen des Parameters zurück. |
| [get_ParameterType](./get_parametertype/)() const | Gibt den Typ dieses Parameters zurück. |
| [get_Position](./get_position/)() const | Gibt die nullbasierte Position des Parameters in der formalen Parameterliste zurück. |
| [ParameterInfo](./parameterinfo/)() | Initialisiert eine neue Instanz der Klasse [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Initialisiert eine neue Instanz der Klasse [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Setzt den Namen des Parameters. |
| [SetOptional](./setoptional/)(bool) | Setzt das optionale Flag. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Setzt den Typ des Parameters. |
| [SetPosition](./setposition/)(int) | Setzt die Position des Parameters in der Parameterliste. |
| [ToString](./tostring/)() const override | Gibt eine Zeichenkette zurück, die die aktuelle [ParameterInfo](./) darstellt. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
