---
title: "Aspose::Font::Ttf::TtfEncodingParameters class"
linktitle: "TtfEncodingParameters"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Ttf::TtfEncodingParameters class. Представляет параметры кодирования TTF в C++."
type: docs
weight: 500
url: /ru/cpp/aspose.font.ttf/ttfencodingparameters/
---
## TtfEncodingParameters class


Представляет параметры кодировки TTF.

```cpp
class TtfEncodingParameters : public Aspose::Font::IEncodingParameters
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_PlatformId](./get_platformid/)() const | Получает значение PlatformId. |
| [get_PlatformSpecificId](./get_platformspecificid/)() const | Получает значение PlatformSpecificId. |
| [set_PlatformId](./set_platformid/)(uint16_t) | Устанавливает значение PlatformId. |
| [set_PlatformSpecificId](./set_platformspecificid/)(uint16_t) | Устанавливает значение PlatformSpecificId. |
| [TtfEncodingParameters](./ttfencodingparameters/)(uint16_t, uint16_t) | Инициализирует новый экземпляр класса [TtfEncodingParameters](./). Принимает Platform Id и Platform-specific encoding id в качестве параметров. Эти параметры используются для запроса специальной подтаблицы CMap из основной таблицы шрифтов CMap, см. таблицу 'CMap', 'name' в спецификации файла OpenType [Font](../../aspose.font/font/). |
## Примечания


Должен использоваться для запроса конкретной кодировки из TTF [Font](../../aspose.font/font/).
## См. также

* Class [IEncodingParameters](../../aspose.font/iencodingparameters/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
