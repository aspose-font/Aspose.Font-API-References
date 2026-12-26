---
title: "System::Xml::XmlReader::ReadElementString метод"
linktitle: "ReadElementString"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlReader::ReadElementString метод. Считывает элемент, содержащий только текст. Однако рекомендуется вместо этого использовать метод XmlReader::ReadElementContentAsString, поскольку он обеспечивает более простой способ выполнения этой операции в C++."
type: docs
weight: 6400
url: /ru/cpp/system.xml/xmlreader/readelementstring/
---
## XmlReader::ReadElementString() method


Считывает элемент, содержащий только текст. Однако рекомендуется вместо этого использовать метод [XmlReader::ReadElementContentAsString](../readelementcontentasstring/), поскольку он обеспечивает более простой способ выполнения этой операции.

```cpp
virtual String System::Xml::XmlReader::ReadElementString()
```


### ReturnValue

Текст, содержащийся в считанном элементе. Пустая строка, если элемент пуст.

## См. также

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String, String) method


Проверяет, что значения [XmlReader::get_LocalName](../get_localname/) и [XmlReader::get_NamespaceURI](../get_namespaceuri/) найденного элемента соответствуют заданным строкам перед считыванием элемента, содержащего только текст. Однако рекомендуется вместо этого использовать метод [XmlReader::ReadElementContentAsString](../readelementcontentasstring/), поскольку он обеспечивает более простой способ выполнения этой операции.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String localname, String ns)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| localname | Строка | Локальное имя для проверки. |
| ns | Строка | URI пространства имён для проверки. |

### ReturnValue

Текст, содержащийся в считанном элементе. Пустая строка, если элемент пуст.

## См. также

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
## XmlReader::ReadElementString(String) method


Проверяет, что значение [XmlReader::get_Name](../get_name/) найденного элемента соответствует заданной строке перед считыванием элемента, содержащего только текст. Однако рекомендуется вместо этого использовать метод [XmlReader::ReadElementContentAsString](../readelementcontentasstring/), поскольку он обеспечивает более простой способ выполнения этой операции.

```cpp
virtual String System::Xml::XmlReader::ReadElementString(String name)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | Строка | Имя для проверки. |

### ReturnValue

Текст, содержащийся в считанном элементе. Пустая строка, если элемент пуст.

## См. также

* Class [String](../../../system/string/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
