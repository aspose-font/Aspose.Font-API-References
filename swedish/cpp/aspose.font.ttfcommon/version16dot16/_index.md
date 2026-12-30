---
title: "Aspose::Font::TtfCommon::Version16Dot16 class"
linktitle: "Version16Dot16"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::TtfCommon::Version16Dot16 class. Representerar Version16Dot16-datatyp i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.ttfcommon/version16dot16/
---
## Version16Dot16 class


Representerar [Version16Dot16](./) datatyp.

```cpp
class Version16Dot16 : public System::ICloneable
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Clone](./clone/)() override | Skapa en kopia av [Version16Dot16](./) objektet. |
| [get_MajorNumber](./get_majornumber/)() const | Hämtar huvudversionsnummer. Värdet har bara mening i hexadecimal notation, till exempel version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: {0, 0, 80, 0}, vilket har den hexadecimala representationen 0x00005000. Efter att ha läst denna version från teckensnittsfilen kommer huvud- och undernummer för objektet [Version16Dot16](./) att vara 0 respektive 20480. Och dessa värden i hexadecimalt format är 0x0000 och 0x5000. |
| [get_MinorNumber](./get_minornumber/)() const | Hämtar underversionsnummer. Värdet har bara mening i hexadecimal notation, till exempel version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: {0, 0, 80, 0}, vilket har den hexadecimala representationen 0x00005000. Efter att ha läst denna version från teckensnittsfilen kommer huvud- och undernummer för objektet [Version16Dot16](./) att vara 0 respektive 20480. Och dessa värden i hexadecimalt format är 0x0000 och 0x5000. |
| [get_RawBytes](./get_rawbytes/)() | Hämtar alla råa bitar för [Version16Dot16](./) versionsnummer som en bytearray med storlek 4 byte. |
| [set_MajorNumber](./set_majornumber/)(uint16_t) | Ställer in huvudversionsnummer. Värdet har bara mening i hexadecimal notation, till exempel version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: {0, 0, 80, 0}, vilket har den hexadecimala representationen 0x00005000. Efter att ha läst denna version från teckensnittsfilen kommer huvud- och undernummer för objektet [Version16Dot16](./) att vara 0 respektive 20480. Och dessa värden i hexadecimalt format är 0x0000 och 0x5000. |
| [set_MinorNumber](./set_minornumber/)(uint16_t) | Ställer in underversionsnummer. Värdet har bara mening i hexadecimal notation, till exempel version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: {0, 0, 80, 0}, vilket har den hexadecimala representationen 0x00005000. Efter att ha läst denna version från teckensnittsfilen kommer huvud- och undernummer för objektet [Version16Dot16](./) att vara 0 respektive 20480. Och dessa värden i hexadecimalt format är 0x0000 och 0x5000. |
| [ToString](./tostring/)() const override | Returnerar versionsvärde som en formaterad sträng. Till exempel "0.5", "1.1", "3.0" osv. |
| [Version16Dot16](./version16dot16/)() | Konstruktor. |
| [Version16Dot16](./version16dot16/)(uint16_t, uint16_t) | Konstruktor. |
## Se även

* Class [ICloneable](../../system/icloneable/)
* Namespace [Aspose::Font::TtfCommon](../)
* Library [Aspose.Font for C++](../../)
