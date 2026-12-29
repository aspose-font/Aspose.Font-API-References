---
title: "Класс System::Text::EncodingProvider"
linktitle: "EncodingProvider"
second_title: "Aspose.Font для C++"
description: "Класс System::Text::EncodingProvider. Представляет базовый класс для провайдеров кодировок, которые предоставляют информацию о кодировке символов в C++."
type: docs
weight: 2100
url: /ru/cpp/system.text/encodingprovider/
---
## EncodingProvider class


Представляет базовый класс для провайдеров кодировок, которые предоставляют информацию о символных кодировках.

```cpp
class EncodingProvider : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [GetEncoding](./getencoding/)(const String\&) | Получает кодировку, связанную с указанным именем. |
| virtual [GetEncoding](./getencoding/)(int) | Получает кодировку, связанную с указанным идентификатором кодовой страницы. |
## Примечания


Производные классы переопределяют методы GetEncoding, чтобы обеспечить поддержку конкретных кодировок символов или изменить поведение системы по умолчанию при разрешении кодировок.
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
