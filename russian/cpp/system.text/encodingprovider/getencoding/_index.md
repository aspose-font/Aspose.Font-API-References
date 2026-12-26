---
title: "System::Text::EncodingProvider::GetEncoding метод"
linktitle: "GetEncoding"
second_title: "Aspose.Font для C++"
description: "System::Text::EncodingProvider::GetEncoding метод. Получает кодировку, связанную с указанным именем, в C++."
type: docs
weight: 100
url: /ru/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Получает кодировку, связанную с указанным именем.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| name | const String\& | Имя кодировки для получения. |

### ReturnValue

Указатель shared pointer на объект [Encoding](../../encoding/), связанный с указанным именем, или nullptr, если кодировка не поддерживается этим провайдером.
## Примечания



Этот метод предназначен для переопределения в производном классе.

## См. также

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Получает кодировку, связанную с указанным идентификатором кодовой страницы.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| страница кодов | int | Идентификатор страницы кодов кодировки для получения. |

### ReturnValue

Указатель shared pointer на объект [Encoding](../../encoding/), связанный с указанной страницей кодов, или nullptr, если кодировка не поддерживается этим провайдером.
## Примечания



Этот метод предназначен для переопределения в производном классе.

## См. также

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
