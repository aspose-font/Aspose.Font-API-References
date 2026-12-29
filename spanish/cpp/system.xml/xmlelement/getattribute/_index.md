---
title: "System::Xml::XmlElement::GetAttribute método"
linktitle: "GetAttribute"
second_title: "Aspose.Font para C++"
description: "System::Xml::XmlElement::GetAttribute método. Devuelve el valor del atributo con el nombre local y el URI del espacio de nombres especificados en C++."
type: docs
weight: 1300
url: /es/cpp/system.xml/xmlelement/getattribute/
---
## XmlElement::GetAttribute(String, String) method


Devuelve el valor del atributo con el nombre local y el URI del espacio de nombres especificados.

```cpp
virtual String System::Xml::XmlElement::GetAttribute(String localName, String namespaceURI)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| localName | Cadena | El nombre local del atributo a recuperar. |
| namespaceURI | Cadena | El URI del espacio de nombres del atributo a recuperar. |

### ReturnValue

El valor del atributo especificado. Se devuelve una cadena vacía si no se encuentra un atributo coincidente o si el atributo no tiene un valor especificado o predeterminado.

## Ver también

* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlElement::GetAttribute(String) method


Devuelve el valor del atributo con el nombre especificado.

```cpp
virtual String System::Xml::XmlElement::GetAttribute(String name)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| nombre | Cadena | El nombre del atributo a recuperar. Este es un nombre calificado. Se compara con el valor de **get_Name** del nodo coincidente. |

### ReturnValue

El valor del atributo especificado. Se devuelve una cadena vacía si no se encuentra un atributo coincidente o si el atributo no tiene un valor especificado o predeterminado.

## Ver también

* Class [String](../../../system/string/)
* Class [XmlElement](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
