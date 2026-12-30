---
title: "System::Drawing::Imaging::Encoder-klass"
linktitle: "Encoder"
second_title: "Aspose.Font för C++"
description: "System::Drawing::Imaging::Encoder-klass. Representerar ett GUID som är associerat med en uppsättning bildkodarparametrar. Objekt av denna klass bör endast allokeras med System::MakeObject()-funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en System::SmartPtr-pekare och använd denna pekare för att skicka den till funktioner som argument i C++."
type: docs
weight: 500
url: /sv/cpp/system.drawing.imaging/encoder/
---
## Encoder class


Representerar ett GUID som är associerat med en uppsättning bildkodarparametrar. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/) funktionen. Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

```cpp
class Encoder : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Encoder](./encoder/)(const Guid\&) | Skapar en ny instans av [Encoder](./)-klassen. |
| [get_Guid](./get_guid/)() const | Returnerar ett GUID som specificerar en uppsättning bildkodarparametrar som det aktuella objektet representerar. |
## Fält

| Fält | Beskrivning |
| --- | --- |
| static [ChrominanceTable](./chrominancetable/) | En instans av [Encoder](./)-klassen som representerar kategori för krominans‑tabellparameter. |
| static [ColorDepth](./colordepth/) | En instans av [Encoder](./)-klassen som representerar kategori för färgdjup‑parameter. |
| static [Compression](./compression/) | En instans av [Encoder](./)-klassen som representerar kategori för komprimeringsparameter. |
| static [LuminanceTable](./luminancetable/) | En instans av [Encoder](./)-klassen som representerar kategori för luminans‑tabellparameter. |
| static [Quality](./quality/) | En instans av [Encoder](./)-klassen som representerar kategori för kvalitetsparameter. |
| static [RenderMethod](./rendermethod/) | En instans av [Encoder](./)-klassen som representerar kategori för renderingsmetod‑parameter. |
| static [SaveFlag](./saveflag/) | En instans av [Encoder](./)-klassen som representerar kategori för sparaflaggsparameter. |
| static [ScanMethod](./scanmethod/) | En instans av [Encoder](./)-klassen som representerar kategori för skanningsmetod‑parameter. |
| static [Transformation](./transformation/) | En instans av [Encoder](./)-klassen som representerar kategori för transformationsparameter. |
| static [Version](./version/) | En instans av [Encoder](./)-klassen som representerar kategori för versionsparameter. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Imaging](../)
* Library [Aspose.Font for C++](../../)
