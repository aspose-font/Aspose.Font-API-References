---
title: "System::Xml::XmlReaderSettings::get_NameTable método"
linktitle: "get_NameTable"
second_title: "Aspose.Font para C++"
description: "System::Xml::XmlReaderSettings::get_NameTable método. Devuelve el XmlNameTable utilizado para comparaciones de cadenas atomizadas en C++."
type: docs
weight: 1500
url: /es/cpp/system.xml/xmlreadersettings/get_nametable/
---
## XmlReaderSettings::get_NameTable method


Devuelve el [XmlNameTable](../../xmlnametable/) utilizado para comparaciones de cadenas atomizadas.

```cpp
SharedPtr<XmlNameTable> System::Xml::XmlReaderSettings::get_NameTable()
```


### ReturnValue

El [XmlNameTable](../../xmlnametable/) que almacena todas las cadenas atomizadas usadas por todas las instancias de [XmlReader](../../xmlreader/) creadas usando este objeto [XmlReaderSettings](../). El valor predeterminado es **nullptr**. La instancia de [XmlReader](../../xmlreader/) creada usará una nueva [NameTable](../../nametable/) vacía si este valor es **nullptr**.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [XmlNameTable](../../xmlnametable/)
* Class [XmlReaderSettings](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
