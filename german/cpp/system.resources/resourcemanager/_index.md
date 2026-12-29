---
title: "System::Resources::ResourceManager Klasse"
linktitle: "ResourceManager"
second_title: "Aspose.Font für C++"
description: "System::Resources::ResourceManager Klasse. Stellt eine API zum Verwalten von Ressourcen bereit. Nicht implementiert. Objekte dieser Klasse sollten nur mit der Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Umwickeln Sie diese Klasse immer mit einem System::SmartPtr‑Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 100
url: /de/cpp/system.resources/resourcemanager/
---
## ResourceManager class


Stellt eine API zum Verwalten von Ressourcen bereit. Nicht implementiert. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Umwickeln Sie diese Klasse immer mit dem [System::SmartPtr](../../system/smartptr/)-Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class ResourceManager : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [GetObject__](./getobject__/)(String) | Liest ein Objekt aus der Ressource. Der Name ist nicht GetObject(), um das Define-Problem von GetObjectA zu umgehen. |
| virtual [GetObject__](./getobject__/)(String, SharedPtr\<System::Globalization::CultureInfo\>) | Liest ein Objekt aus der Ressource. Der Name ist nicht GetObject(), um das Define-Problem von GetObjectA zu umgehen. |
| virtual [GetString](./getstring/)(String) | Liest Zeichenketten‑Ressource. |
| virtual [GetString](./getstring/)(String, SharedPtr\<System::Globalization::CultureInfo\>) | Liest Zeichenketten‑Ressource. |
| [ResourceManager](./resourcemanager/)(const String\&, const SharedPtr\<Reflection::Assembly\>\&) | RTTI-Informationen. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Resources](../)
* Library [Aspose.Font for C++](../../)
