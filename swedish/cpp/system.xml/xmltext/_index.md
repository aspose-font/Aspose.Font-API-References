---
title: "System::Xml::XmlText class"
linktitle: "XmlText"
second_title: "Aspose.Font för C++"
description: "System::Xml::XmlText class. Representerar textinnehållet i ett element eller attribut i C++."
type: docs
weight: 3800
url: /sv/cpp/system.xml/xmltext/
---
## XmlText class


Representerar textinnehållet i ett element eller attribut.

```cpp
class XmlText : public System::Xml::XmlCharacterData
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [CloneNode](./clonenode/)(bool) override | Skapar en duplicering av denna nod. |
| [get_LocalName](./get_localname/)() override | Returnerar nodens lokala namn. |
| [get_Name](./get_name/)() override | Returnerar nodens kvalificerade namn. |
| [get_NodeType](./get_nodetype/)() override | Returnerar typen för den aktuella noden. |
| [get_PreviousText](./get_previoustext/)() override | Returnerar textnoden som omedelbart föregår denna nod. |
| [get_Value](./get_value/)() override | Returnerar värdet av noden. |
| [set_Value](./set_value/)(String) override | Ställer in värdet på noden. |
| virtual [SplitText](./splittext/)(int32_t) | Delar noden i två noder vid den angivna förskjutningen och behåller båda i trädet som syskon. |
| [WriteContentTo](./writecontentto/)(const SharedPtr\<XmlWriter\>\&) override | Sparar alla barn till noden till den angivna [XmlWriter](../xmlwriter/). [XmlText](./)-noder har inga barn, så den här metoden har ingen effekt. |
| [WriteTo](./writeto/)(const SharedPtr\<XmlWriter\>\&) override | Sparar noden till den angivna [XmlWriter](../xmlwriter/). |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [Ptr](./ptr/) | Ett alias för en delad pekare till en instans av denna klass. |
## Anmärkningar



Objekt av denna klass bör endast allokeras med funktionen [System::MakeObject()](../../system/makeobject/). Skapa aldrig instanser av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Wrappa alltid denna klass i en [System::SmartPtr](../../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument.

## Se även

* Class [XmlCharacterData](../xmlcharacterdata/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
