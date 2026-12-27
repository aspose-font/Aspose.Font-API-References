---
title: "System::Xml::XmlNodeReader::ReadString método"
linktitle: "ReadString"
second_title: "Aspose.Font para C++"
description: "System::Xml::XmlNodeReader::ReadString método. Lee el contenido de un elemento o nodo de texto como una cadena en C++."
type: docs
weight: 3600
url: /es/cpp/system.xml/xmlnodereader/readstring/
---
## XmlNodeReader::ReadString method


Lee el contenido de un elemento o nodo de texto como una cadena.

```cpp
String System::Xml::XmlNodeReader::ReadString() override
```


### ReturnValue

El contenido del elemento o nodo similar a texto (Esto puede incluir CDATA, [Text](../../../system.text/) nodos, y así sucesivamente). Puede ser una cadena vacía si el lector está posicionado en algo que no sea un elemento o nodo de texto, o si no hay más contenido de texto que devolver en el contexto actual. Nota: El nodo de texto puede ser tanto un elemento como un nodo de texto de atributo.

## Ver también

* Class [String](../../../system/string/)
* Class [XmlNodeReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
