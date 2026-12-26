---
title: "System::IO::BinaryReader::Read метод"
linktitle: "Read"
second_title: "Aspose.Font для C++"
description: "System::IO::BinaryReader::Read метод. Считывает один символ из входного потока в C++."
type: docs
weight: 700
url: /ru/cpp/system.io/binaryreader/read/
---
## BinaryReader::Read() method


Считывает один символ из входного потока.

```cpp
virtual int System::IO::BinaryReader::Read()
```


### ReturnValue

Считать символ, закодированный в UTF-16; если считанный символ представлен двумя кодовыми точками в кодировке UTF-16, то возвращается только старший суррогат.

## См. также

* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BinaryReader::Read(ArrayPtr\<char_t\>, int, int) method


Считывает указанное количество символов из входного потока, преобразует их в кодировку UTF-16 и записывает полученные символы UTF-16 в указанный массив символов, начиная с указанной позиции.

```cpp
virtual int System::IO::BinaryReader::Read(ArrayPtr<char_t> buffer, int index, int count)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | ArrayPtr\<char_t\> | Массив символов UTF-16, в который записываются символы, считанные из входного потока |
| индекс | int | Нулевой индекс в **buffer**, с которого начинать запись |
| count | int | Количество символов для чтения из потока |

### ReturnValue

Количество символов, считанных из входного потока

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## BinaryReader::Read(ArrayPtr\<uint8_t\>, int, int) method


Считывает указанное количество байтов из входного потока и записывает их в указанный массив байтов.

```cpp
virtual int System::IO::BinaryReader::Read(ArrayPtr<uint8_t> buffer, int index, int count)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| буфер | ArrayPtr\<uint8_t\> | Массив байтов, в который записываются считанные байты |
| индекс | int | Нулевая позиция в **buffer**, с которой начинать запись |
| count | int | Количество байтов для чтения |

### ReturnValue

Количество прочитанных байтов

## См. также

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [BinaryReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
