---
title: "System::Text::UnicodeEncoding класс"
linktitle: "UnicodeEncoding"
second_title: "Aspose.Font для C++"
description: "System::Text::UnicodeEncoding класс. Кодировка Unicode. Объекты этого класса должны создаваться только с помощью функции System::MakeObject(). Никогда не создавайте экземпляр этого типа в стеке или с помощью оператора new, так как это приведёт к ошибкам выполнения и/или сбоям утверждений. Всегда оборачивайте этот класс в указатель System::SmartPtr и используйте этот указатель для передачи в функции в качестве аргумента в C++."
type: docs
weight: 2700
url: /ru/cpp/system.text/unicodeencoding/
---
## UnicodeEncoding class


[Unicode](../../system.text.unicode/) encoding. Objects of this class should only be allocated using [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class UnicodeEncoding : public System::Text::ICUEncoding
```

## Методы

| Метод | Описание |
| --- | --- |
| [Clone](./clone/)() override | Клонирует объект кодировки. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | Сравнивает кодировки. |
| [GetHashCode](./gethashcode/)() const override | Хеширует кодировку. |
| [GetMaxByteCount](./getmaxbytecount/)(int) override | Получить максимальное количество байтов, необходимое для кодирования заданного количества символов. |
| [GetMaxCharCount](./getmaxcharcount/)(int) override | Получить максимальное количество символов, необходимое для декодирования заданного количества байтов. |
| [GetPreamble](./getpreamble/)() override | Возвращает последовательность байтов, обозначающую кодировку (например, BOM). |
| [operator==](./operator==/)(const UnicodeEncoding\&) const | Сравнивает кодировки по кодовым страницам и флагам. |
| [UnicodeEncoding](./unicodeencoding/)() | Конструктор. |
| [UnicodeEncoding](./unicodeencoding/)(bool, bool) | Конструктор. |
| [UnicodeEncoding](./unicodeencoding/)(bool, bool, bool) | Конструктор. |
## Поля

| Поле | Описание |
| --- | --- |
| static constexpr [BIG_UNICODE_CODE_PAGE](./big_unicode_code_page/) | Номер кодовой страницы в порядке big endian. |
| static constexpr [DEFAULT_CODE_PAGE](../encoding/default_code_page/) | Значение кодовой страницы по умолчанию. |
| static constexpr [UNICODE_CODE_PAGE](./unicode_code_page/) | Номер кодовой страницы в порядке little endian. |
## См. также

* Class [ICUEncoding](../icuencoding/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
