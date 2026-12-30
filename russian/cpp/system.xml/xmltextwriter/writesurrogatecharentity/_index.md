---
title: "System::Xml::XmlTextWriter::WriteSurrogateCharEntity метод"
linktitle: "WriteSurrogateCharEntity"
second_title: "Aspose.Font для C++"
description: "System::Xml::XmlTextWriter::WriteSurrogateCharEntity метод. Генерирует и записывает сущность суррогатного символа для пары суррогатных символов в C++."
type: docs
weight: 4000
url: /ru/cpp/system.xml/xmltextwriter/writesurrogatecharentity/
---
## XmlTextWriter::WriteSurrogateCharEntity method


Генерирует и записывает символьную сущность суррогатной пары символов.

```cpp
void System::Xml::XmlTextWriter::WriteSurrogateCharEntity(char16_t lowChar, char16_t highChar) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| lowChar | char16_t | Нижний суррогат. Должен быть значением в диапазоне от **0xDC00** до **0xDFFF**. |
| highChar | char16_t | Верхний суррогат. Должен быть значением в диапазоне от **0xD800** до **0xDBFF**. |

## См. также

* Class [XmlTextWriter](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
