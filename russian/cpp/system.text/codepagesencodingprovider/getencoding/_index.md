---
title: "System::Text::CodePagesEncodingProvider::GetEncoding метод"
linktitle: "GetEncoding"
second_title: "Aspose.Font для C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding метод. Получает кодировку, связанную с указанным именем, в C++."
type: docs
weight: 200
url: /ru/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Получает кодировку, связанную с указанным именем.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | const String\& | Имя кодировки для получения. |

### ReturnValue

Указатель shared pointer на объект [Encoding](../../encoding/), связанный с указанным именем, или nullptr, если кодировка не поддерживается этим провайдером.
## Примечания



Переопределяет метод базового класса для обеспечения разрешения кодировки, специфичной для кодовой страницы.

## См. также

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Получает кодировку, связанную с указанным идентификатором кодовой страницы.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| страница кодов | int | Идентификатор страницы кодов кодировки для получения. |

### ReturnValue

Указатель shared pointer на объект [Encoding](../../encoding/), связанный с указанной страницей кодов, или nullptr, если кодировка не поддерживается этим провайдером.
## Примечания



Переопределяет метод базового класса для обеспечения разрешения кодировки, специфичной для кодовой страницы.

## См. также

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
