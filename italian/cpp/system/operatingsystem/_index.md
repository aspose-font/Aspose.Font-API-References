---
title: "System::OperatingSystem classe"
linktitle: "OperatingSystem"
second_title: "Aspose.Font per C++"
description: "classe System::OperatingSystem. Rappresenta un sistema operativo specifico e fornisce informazioni su di esso. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 5700
url: /it/cpp/system/operatingsystem/
---
## OperatingSystem class


Rappresenta un sistema operativo specifico e fornisce informazioni su di esso. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento.

```cpp
class OperatingSystem
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Platform](./get_platform/)() const | Restituisce l'identificatore della piattaforma del sistema operativo rappresentato dall'oggetto corrente. |
| [get_ServicePack](./get_servicepack/)() const | Restituisce il nome del service pack del sistema operativo rappresentato dall'oggetto corrente. |
| [get_Version](./get_version/)() const | Restituisce un riferimento costante a un oggetto [Version](../version/) che rappresenta la versione del sistema operativo rappresentato dall'oggetto corrente. |
| [get_VersionString](./get_versionstring/)() const | Restituisce la rappresentazione stringa della versione del sistema operativo rappresentato dall'oggetto corrente. |
| static [IsFreeBSD](./isfreebsd/)() | Indica se l'applicazione corrente è in esecuzione su FreeBSD. |
| static [IsLinux](./islinux/)() | Indica se l'applicazione corrente è in esecuzione su Linux. |
| static [IsMacOS](./ismacos/)() | Indica se l'applicazione corrente è in esecuzione su MacOS. |
| static [IsOSPlatform](./isosplatform/)(const String\&) | Indica se l'applicazione corrente è in esecuzione sulla piattaforma specificata. |
| static [IsWindows](./iswindows/)() | Indica se l'applicazione corrente è in esecuzione su [Windows](../../system.windows/). |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&) | Costruisce un'istanza che rappresenta un sistema operativo specificato con un determinato ID piattaforma e versione. |
| [OperatingSystem](./operatingsystem/)(PlatformID, const Version\&, const String\&) | Costruisce un'istanza che rappresenta un sistema operativo specificato con un determinato ID piattaforma, versione e service pack. |
| [ToString](./tostring/)() const | Restituisce la rappresentazione stringa della versione del sistema operativo rappresentato dall'oggetto corrente. |
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
