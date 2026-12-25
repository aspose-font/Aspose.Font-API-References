---
title: "System::Xml::XmlWriter::LookupPrefix‑Methode"
linktitle: "LookupPrefix"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlWriter::LookupPrefix‑Methode. Wenn sie in einer abgeleiteten Klasse überschrieben wird, gibt sie das dem aktuellen Namespace‑Scope am nächsten liegende Präfix für den Namespace‑URI in C++ zurück."
type: docs
weight: 800
url: /de/cpp/system.xml/xmlwriter/lookupprefix/
---
## XmlWriter::LookupPrefix method


Wenn in einer abgeleiteten Klasse überschrieben, gibt es das nächstgelegene Präfix zurück, das im aktuellen Namensraum‑Bereich für die Namespace‑URI definiert ist.

```cpp
virtual String System::Xml::XmlWriter::LookupPrefix(String ns)=0
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| ns | String | Die Namespace-URI, deren Präfix Sie finden möchten. |

### ReturnValue

Das passende Präfix oder **nullptr**, falls im aktuellen Scope kein passender Namespace‑URI gefunden wird.

## Siehe auch

* Class [String](../../../system/string/)
* Class [XmlWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
