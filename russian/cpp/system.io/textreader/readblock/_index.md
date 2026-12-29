---
title: "метод System::IO::TextReader::ReadBlock"
linktitle: "ReadBlock"
second_title: "Aspose.Font для C++"
description: "Метод System::IO::TextReader::ReadBlock. Считывает указанное максимальное количество символов из текущего текстового читателя и записывает данные в буфер, начиная с указанного индекса в C++."
type: docs
weight: 500
url: /ru/cpp/system.io/textreader/readblock/
---
## TextReader::ReadBlock method


Считывает указанное максимальное количество символов из текущего TextReader и записывает данные в буфер, начиная с указанного индекса.

```cpp
virtual int System::IO::TextReader::ReadBlock(ArrayPtr<char_t> buffer, int index, int count)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | ArrayPtr\<char_t\> | Буфер символов для записи считанных данных |
| индекс | int | 0‑базовый индекс в **buffer** для начала записи |
| count | int | Максимальное количество символов для чтения |

### ReturnValue

Фактическое количество считанных символов

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [TextReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
