---
title: "Класс System::Text::Encoder"
linktitle: "Encoder"
second_title: "Aspose.Font для C++"
description: "Класс System::Text::Encoder. Инкапсулирует кодирование последовательности символов в последовательность байтов. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи его в функции в качестве аргумента в C++."
type: docs
weight: 1000
url: /ru/cpp/system.text/encoder/
---
## Encoder class


Инкапсулирует кодирование последовательности символов в последовательность байтов. Объекты этого класса должны создаваться только с помощью функции [System::MakeObject()](../../system/makeobject/). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель [System::SmartPtr](../../system/smartptr/) и используйте этот указатель для передачи его в функции в качестве аргумента.

```cpp
class Encoder : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [Convert](./convert/)(ArrayPtr\<char_t\>, int, int, ArrayPtr\<uint8_t\>, int, int, bool, int\&, int\&, bool\&) | Преобразует символы в байты. |
| virtual [Convert](./convert/)(const char_t *, int, uint8_t *, int, bool, int\&, int\&, bool\&) | Преобразует символы в байты. |
| [get_Fallback](./get_fallback/)() const | Получает fallback обработки ошибок. |
| [get_FallbackBuffer](./get_fallbackbuffer/)() const | Получает буфер fallback. |
| virtual [GetByteCount](./getbytecount/)(ArrayPtr\<char_t\>, int, int, bool) | Получает количество байтов, необходимых для кодирования буфера. |
| virtual [GetByteCount](./getbytecount/)(const char_t *, int, bool) | Получает количество байтов, необходимых для кодирования буфера. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<char_t\>, int, int, ArrayPtr\<uint8_t\>, int, bool) | Получает байты, полученные в результате кодирования буфера. |
| virtual [GetBytes](./getbytes/)(const char_t *, int, uint8_t *, int, bool) | Получает байты, полученные в результате кодирования буфера. |
| virtual [Reset](./reset/)() | Очищает внутреннее состояние кодировщика. |
| [set_Fallback](./set_fallback/)(const EncoderFallbackPtr\&) | Устанавливает fallback обработки ошибок. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
