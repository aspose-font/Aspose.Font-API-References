---
title: "System::Text::Encoding класс"
linktitle: "Кодировка"
second_title: "Aspose.Font для C++"
description: "System::Text::Encoding класс. Службы кодировки в C++."
type: docs
weight: 1700
url: /ru/cpp/system.text/encoding/
---
## Encoding class


[Encoding](./) services.

```cpp
class Encoding : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| virtual [Clone](./clone/)() | Клонирует объект кодировки. |
| static [Convert](./convert/)(const EncodingPtr\&, const EncodingPtr\&, const ArrayPtr\<uint8_t\>\&) | Преобразует байты между двумя кодировками. |
| static [Convert](./convert/)(const EncodingPtr\&, const EncodingPtr\&, const ArrayPtr\<uint8_t\>\&, int, int) | Преобразует байты между двумя кодировками. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | Сравнивает кодировки. |
| static [get_ASCII](./get_ascii/)() | Получает кодировку ASCII. |
| static [get_BigEndianUnicode](./get_bigendianunicode/)() | Получает стандартный объект кодировки big-endian [Unicode](../../system.text.unicode/). |
| static [get_BigEndianUTF32](./get_bigendianutf32/)() | Получает стандартный объект кодировки big-endian UTF-32. |
| virtual [get_BodyName](./get_bodyname/)() | Получает имя кодировки, совместимое с телом почтового агента. |
| virtual [get_CodePage](./get_codepage/)() | Получает идентификатор кодовой страницы [Windows](../../system.windows/). |
| [get_DecoderFallback](./get_decoderfallback/)() const | Получает резервный декодер. |
| static [get_Default](./get_default/)() | Получает кодировку по умолчанию. |
| [get_EncoderFallback](./get_encoderfallback/)() const | Получает резервный кодировщик. |
| virtual [get_EncodingName](./get_encodingname/)() | Получает человекочитаемое имя кодировки. |
| virtual [get_HeaderName](./get_headername/)() | Получает имя кодировки, совместимое с заголовком почтового агента. |
| virtual [get_IsBrowserDisplay](./get_isbrowserdisplay/)() | Проверяет, может ли кодировка использоваться в браузере для отображения содержимого. |
| virtual [get_IsBrowserSave](./get_isbrowsersave/)() | Проверяет, может ли кодировка использоваться в браузере для сохранения содержимого. |
| virtual [get_IsMailNewsDisplay](./get_ismailnewsdisplay/)() | Проверяет, может ли кодировка использоваться в почтовом клиенте для отображения содержимого. |
| virtual [get_IsMailNewsSave](./get_ismailnewssave/)() | Проверяет, может ли кодировка использоваться в почтовом клиенте для сохранения содержимого. |
| [get_IsReadOnly](./get_isreadonly/)() | Проверяет, является ли кодировка только для чтения. |
| virtual [get_IsSingleByte](./get_issinglebyte/)() | Проверяет, является ли кодировка однобайтовой. |
| static [get_Latin1](./get_latin1/)() | Получает кодировку Latin1. ДЛЯ ВНУТРЕННЕГО ИСПОЛЬЗОВАНИЯ. |
| static [get_Unicode](./get_unicode/)() | Получает стандартный объект кодировки [Unicode](../../system.text.unicode/). |
| static [get_UTF32](./get_utf32/)() |  |
| static [get_UTF7](./get_utf7/)() | Получает стандартный объект кодировки UTF-7. |
| static [get_UTF8](./get_utf8/)() | Получает стандартный объект кодировки UTF-8. |
| static [get_UTF8Unmarked](./get_utf8unmarked/)() | Только внутреннее, для использования библиотеками классов: без маркировки и без проверки ввода. |
| virtual [get_WebName](./get_webname/)() | Получает имя кодировки, совместимое с IANA. |
| virtual [get_WindowsCodePage](./get_windowscodepage/)() | Получает идентификатор кодовой страницы [Windows](../../system.windows/). |
| virtual [GetByteCount](./getbytecount/)(ArrayPtr\<char_t\>, int, int) | Получите количество символов, необходимых для кодирования буфера символов. |
| virtual [GetByteCount](./getbytecount/)(System::Details::ArrayView\<char_t\>, int, int) | Получите количество символов, необходимых для кодирования буфера символов. |
| [GetByteCount](./getbytecount/)(const System::Details::StackArray\<char_t, N\>\&, int, int) | Получите количество символов, необходимых для кодирования буфера символов. |
| virtual [GetByteCount](./getbytecount/)(const String\&) | Получить количество символов, необходимых для кодирования строки. |
| virtual [GetByteCount](./getbytecount/)(ArrayPtr\<char_t\>) | Получите количество символов, необходимых для кодирования буфера символов. |
| virtual [GetByteCount](./getbytecount/)(const char_t *, int) | Получите количество символов, необходимых для кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<char_t\>, int, int, ArrayPtr\<uint8_t\>, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(System::Details::ArrayView\<char_t\>, int, int, System::Details::ArrayView\<uint8_t\>, int) | Получите байты, полученные в результате кодирования буфера символов. |
| [GetBytes](./getbytes/)(System::Details::StackArray\<char_t, SC\>\&, int, int, System::Details::StackArray\<uint8_t, SB\>\&, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(const String\&, int, int, ArrayPtr\<uint8_t\>, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(const String\&) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<char_t\>, int, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(const System::Details::ArrayView\<char_t\>\&, int, int) | Получите байты, полученные в результате кодирования буфера символов. |
| [GetBytes](./getbytes/)(const System::Details::StackArray\<char_t, N\>\&, int, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<char_t\>) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetBytes](./getbytes/)(const char_t *, int, uint8_t *, int) | Получите байты, полученные в результате кодирования буфера символов. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>, int, int) | Получите количество символов, необходимых для декодирования буфера байтов. |
| virtual [GetCharCount](./getcharcount/)(ArrayPtr\<uint8_t\>) | Получите количество символов, необходимых для декодирования буфера байтов. |
| virtual [GetCharCount](./getcharcount/)(const uint8_t *, int) | Получите количество символов, необходимых для декодирования буфера байтов. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int) | Получите символы, полученные в результате декодирования буфера байтов. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>, int, int) | Получите символы, полученные в результате декодирования буфера байтов. |
| virtual [GetChars](./getchars/)(ArrayPtr\<uint8_t\>) | Получите символы, полученные в результате декодирования буфера байтов. |
| virtual [GetChars](./getchars/)(const uint8_t *, int, char_t *, int) | Получите символы, полученные в результате декодирования буфера байтов. |
| virtual [GetDecoder](./getdecoder/)() | Получите декодер, который перенаправляет запросы к этому объекту. |
| virtual [GetEncoder](./getencoder/)() | Получите энкодер, который перенаправляет запросы к этому объекту. |
| static [GetEncoding](./getencoding/)(const String\&) | Получает кодировку по имени. |
| static [GetEncoding](./getencoding/)(int) | Получает кодировку по кодовой странице. |
| static [GetEncoding](./getencoding/)(int, const EncoderFallbackPtr\&, const DecoderFallbackPtr\&) | Получает кодировку по кодовой странице. |
| static [GetEncoding](./getencoding/)(const String\&, const EncoderFallbackPtr\&, const DecoderFallbackPtr\&) | Получает кодировку по имени. |
| static [GetEncodings](./getencodings/)() | Получает список известных кодировок. |
| [GetHashCode](./gethashcode/)() const override | Хеширует кодировку. |
| virtual [GetMaxByteCount](./getmaxbytecount/)(int) | Получить максимальное количество байтов, необходимое для кодирования заданного количества символов. |
| virtual [GetMaxCharCount](./getmaxcharcount/)(int) | Получить максимальное количество символов, необходимое для декодирования заданного количества байтов. |
| virtual [GetPreamble](./getpreamble/)() | Возвращает последовательность байтов, обозначающую кодировку (например, BOM). |
| virtual [GetString](./getstring/)(uint8_t *, int) | Декодирует буфер байтов в строку. |
| [GetString](./getstring/)(const ReadOnlySpan\<uint8_t\>\&) | Декодирует буфер байтов в строку. |
| virtual [GetString](./getstring/)(ArrayPtr\<uint8_t\>) | Декодирует буфер байтов в строку. |
| virtual [GetString](./getstring/)(const System::Details::ArrayView\<uint8_t\>\&) | Декодирует буфер байтов в строку. |
| [GetString](./getstring/)(System::Details::StackArray\<uint8_t, N\>\&) | Декодирует буфер байтов в строку. |
| virtual [GetString](./getstring/)(ArrayPtr\<uint8_t\>, int, int) | Декодирует буфер байтов в строку. |
| virtual [GetString](./getstring/)(const System::Details::ArrayView\<uint8_t\>\&, int, int) | Декодирует буфер байтов в строку. |
| [GetString](./getstring/)(System::Details::StackArray\<uint8_t, N\>, int, int) | Декодирует буфер байтов в строку. |
| static [RegisterProvider](./registerprovider/)(const SharedPtr\<EncodingProvider\>\&) | Регистрирует поставщика кодировок. |
| [set_DecoderFallback](./set_decoderfallback/)(const DecoderFallbackPtr\&) | Устанавливает резерв декодера. |
| [set_EncoderFallback](./set_encoderfallback/)(const EncoderFallbackPtr\&) | Устанавливает резерв кодировщика. |
## Поля

| Поле | Описание |
| --- | --- |
| static constexpr [DEFAULT_CODE_PAGE](./default_code_page/) | Значение кодовой страницы по умолчанию. |
## Typedefs

| Типовое определение | Описание |
| --- | --- |
| [Ptr](./ptr/) | RTTI. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
