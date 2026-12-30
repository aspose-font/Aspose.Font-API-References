---
title: "Aspose::Font::FontEnvironment::set_Strictness метод"
linktitle: "set_Strictness"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::FontEnvironment::set_Strictness метод. Некоторые шрифты могут содержать неожиданные данные, неуказанные функции или быть сильно обрезанными в C++."
type: docs
weight: 600
url: /ru/cpp/aspose.font/fontenvironment/set_strictness/
---
## FontEnvironment::set_Strictness method


Некоторые шрифты могут содержать неожиданные данные, неуказанные функции или быть грубо обрезанными.

```cpp
void Aspose::Font::FontEnvironment::set_Strictness(FontEnvironment::ParsingStrictness value)
```

## Примечания


Настройка Tolerant рекомендуется для потребителей, которые хотят открыть любой шрифт независимо от возможных недостатков [Font](../../font/). Внутренние структуры [Font](../../font/) не гарантируют согласованность. Настройка Strict рекомендуется для потребителей, которые хотят открывать в основном корректные и надёжные шрифты.
## См. также

* Enum [ParsingStrictness](../parsingstrictness/)
* Class [FontEnvironment](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
