---
title: "System::Reflection::FieldAttributes enum"
linktitle: "FieldAttributes"
second_title: "Aspose.Font für C++"
description: "System::Reflection::FieldAttributes enum. Reflektierte Feldattribute in C++."
type: docs
weight: 1300
url: /de/cpp/system.reflection/fieldattributes/
---
## FieldAttributes enum


Reflektierte Feldattribute.

```cpp
enum class FieldAttributes
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| FieldAccessMask | 7 | Maskierung des Zugriffs auf Mitglieder. Verwenden Sie diese Maske, um Zugänglichkeitsinformationen abzurufen. |
| PrivateScope | 0 | Nicht referenzierbare Mitglieder. |
| Private | 1 | Private Mitglieder. |
| FamANDAssem | 2 | Private und assembly-begrenzte Mitglieder. |
| Assembly | 3 | Assembly-begrenzte Mitglieder. |
| Family | 4 | Mitglieder, die vom Typ und von Subtypen aus zugänglich sind. |
| FamORAssem | 5 | Mitglieder, die vom Typ, von Subtypen und vom Assembly aus zugänglich sind. |
| Public | 6 | Mitglieder, die von jedermann aus zugänglich sind. |
| Static | 16 | Statische Mitglieder im Gegensatz zu Instanzmitgliedern. |
| InitOnly | 32 | Konstante Mitglieder, die nur initialisiert, aber nicht geändert werden können. |
| Literal | 64 | Kompilierungszeit-Konstantenmitglieder. |
| NotSerialized | 128 | Nicht serialisierte Mitglieder. |
| SpecialName | 512 | Spezialfeld eines der unten genannten Namen. |
| PinvokeImpl | 8192 | Interop-weitergeleitete Implementierung. |
| ReservedMask | 38144 | Reservierte Flags nur für die Laufzeitverwendung. |
| RTSpecialName | 1024 | Runtim sollte die Namencodierung überprüfen. |
| HasFieldMarshal | 4096 | Marshalling-Informationen sind vorhanden. |
| HasDefault | 32768 | Standardwert ist vorhanden. |
| HasFieldRVA | 256 | RVA ist vorhanden. |

## Siehe auch

* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
