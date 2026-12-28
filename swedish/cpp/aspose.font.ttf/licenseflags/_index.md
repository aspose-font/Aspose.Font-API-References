---
title: "Aspose::Font::Ttf::LicenseFlags klass"
linktitle: "LicenseFlags"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Ttf::LicenseFlags klass. Representerar ett hjälpram för inbäddningsflaggor från ''OS/2''‑tabellen (fält fsType) i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.ttf/licenseflags/
---
## LicenseFlags class


Representerar en hjälparomslag för inbäddningsflaggor från 'OS/2'-tabellen (fältet fsType).

```cpp
class LicenseFlags : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_FSType](./get_fstype/)() const | Hämtar råt fsType‑värde från OS/2‑tabellen eller 0 om detta fält inte finns i tabellen. |
| [get_FSTypeAbsent](./get_fstypeabsent/)() const | Returnerar true om fsType‑flaggan saknas i 'OS/2'-tabellen. |
| [get_IsBitmapOnlyEmbedding](./get_isbitmaponlyembedding/)() | Detekterar om fsType tillåter BitmapOnly‑inbäddning. |
| [get_IsEditableEmbedding](./get_iseditableembedding/)() | Detekterar om fsType tillåter Editable‑inbäddning. |
| [get_IsInstallableEmbedding](./get_isinstallableembedding/)() | Detekterar om fsType är Installable‑inbäddning. |
| [get_IsNoSubsettingEmbedding](./get_isnosubsettingembedding/)() | Detekterar om fsType tillåter NoSubsetting‑inbäddning. |
| [get_IsPreviewAndPrintEmbedding](./get_ispreviewandprintembedding/)() | Detekterar om fsType tillåter Preview‑ och Print‑inbäddning. |
| [get_IsReservedType](./get_isreservedtype/)() | Detekterar om reserverad bit (bit 0) är satt för fsType. |
| [get_IsRestrictedLicenseEmbedding](./get_isrestrictedlicenseembedding/)() | Detekterar om fsType är Restricted [License](../../aspose.font/license/) inbäddning. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
