---
title: "System::Xml::XmlValidatingReader::ReadContentAsBase64‑metoden"
linktitle: "ReadContentAsBase64"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlValidatingReader::ReadContentAsBase64‑metoden. Läser innehållet och returnerar de Base64‑avkodade binära bytena i C++."
type: docs
weight: 4100
url: /sv/cpp/system.xml/xmlvalidatingreader/readcontentasbase64/
---
## XmlValidatingReader::ReadContentAsBase64 method


Läser innehållet och returnerar de Base64‑avkodade binära bytena.

```cpp
int32_t System::Xml::XmlValidatingReader::ReadContentAsBase64(ArrayPtr<uint8_t> buffer, int32_t index, int32_t count) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| buffer | ArrayPtr\<uint8_t\> | Bufferten som texten ska kopieras till. Detta värde kan inte vara **nullptr**. |
| index | int32_t | Offseten i bufferten där kopieringen av resultatet ska börja. |
| count | int32_t | Det maximala antalet byte som ska kopieras till bufferten. Det faktiska antalet kopierade byte returneras från denna metod. |

### ReturnValue

Antalet byte som skrivits till bufferten.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlValidatingReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
