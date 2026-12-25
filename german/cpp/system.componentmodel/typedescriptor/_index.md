---
title: "System::ComponentModel::TypeDescriptor class"
linktitle: "TypeDescriptor"
second_title: "Aspose.Font für C++"
description: "System::ComponentModel::TypeDescriptor Klasse. Dummy-Klasse für Code, der TypeDescriptor verwendet, um nach der Übersetzung zu kompilieren. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs im Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 1500
url: /de/cpp/system.componentmodel/typedescriptor/
---
## TypeDescriptor class


Dummy-Klasse für Code, der TypeDescriptor verwendet, um nach der Übersetzung zu kompilieren. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs im Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse immer in den [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class TypeDescriptor : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| static [GetConverter](./getconverter/)(const TypeInfo\&) | RTTI-Informationen. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
