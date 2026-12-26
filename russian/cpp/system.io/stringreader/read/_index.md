---
title: "System::IO::StringReader::Read метод"
linktitle: "Read"
second_title: "Aspose.Font для C++"
description: "System::IO::StringReader::Read метод. Считывает один символ из потока в C++."
type: docs
weight: 500
url: /ru/cpp/system.io/stringreader/read/
---
## StringReader::Read() method


Считывает один символ из потока.

```cpp
virtual int System::IO::StringReader::Read() override
```


### ReturnValue

Считанный символ или -1, если символ не был считан

## См. также

* Class [StringReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StringReader::Read(ArrayPtr\<char_t\>, int, int) method


Считывает указанное количество символов из потока в указанный массив символов, начиная с указанной позиции.

```cpp
virtual int System::IO::StringReader::Read(ArrayPtr<char_t> buffer, int index, int count) override
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | ArrayPtr\<char_t\> | Массив символов, в который записываются считанные из потока символы |
| индекс | int | Нулевой индекс в **buffer**, с которого начинать запись |
| count | int | Количество символов для чтения из потока |

### ReturnValue

Количество символов, считанных из потока

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
