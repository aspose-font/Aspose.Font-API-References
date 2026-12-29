---
title: "System::OperatingSystem Klasse"
linktitle: "OperatingSystem"
second_title: "Aspose.Font für C++"
description: "System::OperatingSystem Klasse. Stellt ein bestimmtes Betriebssystem dar und liefert Informationen darüber. Objekte dieser Klasse sollten ausschließlich mit der Funktion System::MakeObject() zugewiesen werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 5700
url: /de/cpp/system/operatingsystem/
---
## OperatingSystem class


Stellt ein bestimmtes Betriebssystem dar und liefert Informationen darüber. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../makeobject/) zugewiesen werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben.

```cpp
class OperatingSystem
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [get_Platform](./get_platform/)() const | Gibt die Plattformkennung des vom aktuellen Objekt dargestellten Betriebssystems zurück. |
| [get_ServicePack](./get_servicepack/)() const | Gibt den Namen des Service Packs des vom aktuellen Objekt dargestellten Betriebssystems zurück. |
| [get_Version](./get_version/)() const | Gibt eine konstante Referenz auf ein [Version](../version/) Objekt zurück, das die Version des vom aktuellen Objekt dargestellten Betriebssystems repräsentiert. |
| [get_VersionString](./get_versionstring/)() const | Gibt die String‑Darstellung der Version des vom aktuellen Objekt dargestellten Betriebssystems zurück. |
| static [IsFreeBSD](./isfreebsd/)() | Gibt an, ob die aktuelle Anwendung unter FreeBSD läuft. |
| static [IsLinux](./islinux/)() | Gibt an, ob die aktuelle Anwendung unter Linux läuft. |
| static [IsMacOS](./ismacos/)() | Gibt an, ob die aktuelle Anwendung unter macOS läuft. |
| static [IsOSPlatform](./isosplatform/)(const String\&) | Gibt an, ob die aktuelle Anwendung auf der angegebenen Plattform läuft. |
| static [IsWindows](./iswindows/)() | Gibt an, ob die aktuelle Anwendung auf [Windows](../../system.windows/) läuft. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&) | Erstellt eine Instanz, die ein Betriebssystem darstellt, das durch eine bestimmte Plattform-ID und Version angegeben ist. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&, const String\&) | Erstellt eine Instanz, die ein Betriebssystem darstellt, das durch eine bestimmte Plattform-ID, Version und Service Pack angegeben ist. |
| [ToString](./tostring/)() const | Gibt die String‑Darstellung der Version des vom aktuellen Objekt dargestellten Betriebssystems zurück. |
## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
