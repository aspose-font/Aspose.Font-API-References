---
title: "System::Text::CodePagesEncodingProvider класс"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font для C++"
description: "System::Text::CodePagesEncodingProvider класс. Представляет поставщика кодировок, который предоставляет кодировки для конкретных кодовых страниц в C++."
type: docs
weight: 200
url: /ru/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


Представляет поставщик кодировок, который предоставляет кодировки для конкретных кодовых страниц.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## Методы

| Метод | Описание |
| --- | --- |
| static [get_Instance](./get_instance/)() | Получает единственный экземпляр [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | Получает кодировку, связанную с указанным именем. |
| [GetEncoding](./getencoding/)(int) override | Получает кодировку, связанную с указанным идентификатором кодовой страницы. |
## Примечания


Этот класс обычно используется для регистрации и получения кодировок для кодовых страниц [Windows](../../system.windows/) (например, Windows-1252, ISO-8859-1), которые по умолчанию не поддерживаются в стандартном классе [Encoding](../encoding/) и доступны только в настольной .NET Framework.
## См. также

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
