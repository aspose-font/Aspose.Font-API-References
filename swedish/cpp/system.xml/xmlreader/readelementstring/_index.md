---
title: "System::Xml::XmlReader::ReadElementString‑metod"
linktitle: "ReadElementString"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlReader::ReadElementString‑metod. Läser ett element som endast innehåller text. Det rekommenderas dock att använda XmlReader::ReadElementContentAsString‑metoden istället, eftersom den ger ett mer direkt sätt att hantera denna operation i C++."
type: docs
weight: 6400
url: /sv/cpp/system.xml/xmlreader/readelementstring/
---
## XmlReader::ReadElementString() method


Läser ett element som endast innehåller text. Det rekommenderas dock att använda [XmlReader::ReadElementContentAsString](../readelementcontentasstring/)‑metoden istället, eftersom den ger ett mer direkt sätt att hantera denna operation.

```cpp
virtual String System::Xml::XmlReader::ReadElementString()
```


### ReturnValue

Texten som finns i elementet som lästes. En tom sträng om elementet är tomt.

## Se även

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String, String) method


Kontrollerar att värdena för [XmlReader::get_LocalName](../get_localname/) och [XmlReader::get_NamespaceURI](../get_namespaceuri/) i det hittade elementet matchar de angivna strängarna innan ett text‑endast element läses. Det rekommenderas dock att använda [XmlReader::ReadElementContentAsString](../readelementcontentasstring/)‑metoden istället, eftersom den ger ett mer direkt sätt att hantera denna operation.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String localname, String ns)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| localname | Sträng | Det lokala namnet att kontrollera. |
| ns | Sträng | Namespace‑URI:n att kontrollera. |

### ReturnValue

Texten som finns i elementet som lästes. En tom sträng om elementet är tomt.

## Se även

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String) method


Kontrollerar att värdet för [XmlReader::get_Name](../get_name/) i det hittade elementet matchar den angivna strängen innan ett text‑endast element läses. Det rekommenderas dock att använda [XmlReader::ReadElementContentAsString](../readelementcontentasstring/)‑metoden istället, eftersom den ger ett mer direkt sätt att hantera denna operation.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String name)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | Sträng | Namnet att kontrollera. |

### ReturnValue

Texten som finns i elementet som lästes. En tom sträng om elementet är tomt.

## Se även

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
