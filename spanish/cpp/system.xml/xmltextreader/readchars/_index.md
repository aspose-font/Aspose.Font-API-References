---
title: "System::Xml::XmlTextReader::ReadChars método"
linktitle: "ReadChars"
second_title: "Aspose.Font para C++"
description: "System::Xml::XmlTextReader::ReadChars método. Lee el contenido de texto de un elemento en un búfer de caracteres. Este método está diseñado para leer flujos grandes de texto incrustado llamándolo sucesivamente en C++."
type: docs
weight: 4600
url: /es/cpp/system.xml/xmltextreader/readchars/
---
## XmlTextReader::ReadChars method


Lee el contenido de texto de un elemento en un búfer de caracteres. Este método está diseñado para leer flujos grandes de texto incrustado llamándolo sucesivamente.

```cpp
int32_t System::Xml::XmlTextReader::ReadChars(const ArrayPtr<char16_t> &buffer, int32_t index, int32_t count)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | const ArrayPtr\<char16_t\>\& | La matriz de caracteres que sirve como el búfer al que se escribe el contenido de texto. |
| índice | int32_t | La posición dentro de **buffer** donde el método puede comenzar a escribir el contenido de texto. |
| conteo | int32_t | El número de caracteres a escribir en **buffer**. |

### ReturnValue

El número de caracteres leídos. Esto puede ser 0 si el lector no está posicionado en un elemento o si no hay más contenido de texto que devolver en el contexto actual.

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlTextReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
