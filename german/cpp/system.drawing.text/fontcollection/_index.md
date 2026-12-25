---
title: "System::Drawing::Text::FontCollection‑Klasse"
linktitle: "FontCollection"
second_title: "Aspose.Font für C++"
description: "System::Drawing::Text::FontCollection‑Klasse. Eine Basisklasse für installierte und private Schriftartensammlungen. Objekte dieser Klasse dürfen nur über die Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Pointer ein und verwenden Sie diesen Pointer, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 100
url: /de/cpp/system.drawing.text/fontcollection/
---
## FontCollection class


Eine Basisklasse für installierte und private Schriftartensammlungen. Objekte dieser Klasse dürfen nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/)‑Pointer ein und verwenden Sie diesen Pointer, um ihn als Argument an Funktionen zu übergeben.

```cpp
class FontCollection : public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Dispose](./dispose/)() override | Gibt die vom aktuellen Objekt erworbenen Betriebssystemressourcen frei. |
| virtual [get_Families](./get_families/)() | Gibt ein Array von [FontFamily](../../system.drawing/fontfamily/)-Objekten zurück, die mit der vom aktuellen Objekt dargestellten Schriftfamilien‑Sammlung verknüpft sind. |
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Drawing::Text](../)
* Library [Aspose.Font for C++](../../)
