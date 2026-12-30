---
title: "System::Xml::XmlReader::ReadContentAsBinHex метод"
linktitle: "ReadContentAsBinHex"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlReader::ReadContentAsBinHex метод. Считывает содержимое и возвращает бинарные байты, декодированные из BinHex, в C++."
type: docs
weight: 4100
url: /ru/cpp/system.xml/xmlreader/readcontentasbinhex/
---
## XmlReader::ReadContentAsBinHex method


Считывает содержимое и возвращает декодированные из **BinHex** бинарные байты.

```cpp
virtual int32_t System::Xml::XmlReader::ReadContentAsBinHex(ArrayPtr<uint8_t> buffer, int32_t index, int32_t count)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | ArrayPtr\<uint8_t\> | Буфер, в который копировать полученный текст. Это значение не может быть **nullptr**. |
| индекс | int32_t | Смещение в буфере, с которого начинать копирование результата. |
| count | int32_t | Максимальное количество байтов для копирования в буфер. Фактическое количество скопированных байтов возвращается этим методом. |

### ReturnValue

Количество байтов, записанных в буфер.

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [XmlReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
