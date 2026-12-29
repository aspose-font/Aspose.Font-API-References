---
title: "Класс Aspose::Font::Type1::Type1Encoding"
linktitle: "Type1Encoding"
second_title: "Aspose.Font для C++"
description: "Aspose::Font::Type1::Type1Encoding class. Представляет кодировку Type1Font в C++."
type: docs
weight: 200
url: /ru/cpp/aspose.font.type1/type1encoding/
---
## Type1Encoding class


Представляет кодировку [Type1](../)[Font](../../aspose.font/font/).

```cpp
class Type1Encoding : public Aspose::Font::IFontEncoding,
                      public Aspose::Font::ISupportsNameAddressing
```

## Методы

| Метод | Описание |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | Декодирует Gid в Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор [Type1](../) — это имя глифа, экземпляр класса ([GlyphStringId](../)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Параметризованный метод декодирования. Не поддерживается для типа [Type1](../)[Font](../../aspose.font/font/). |
| [Encode](./encode/)(uint32_t, uint32_t) override | Кодирует глиф. Для шрифтов TTF код символа — Unicode. Не поддерживается для типов [Type1](../)[Font](../../aspose.font/font/). |
| [GetNameToCharCodeIndex](./getnametocharcodeindex/)() override | Возвращает карту сопоставления имени и кода символа. Примечание: код символа не является юникодом. Код символа — это индекс символа в \"таблице\" кодировки [Font](../../aspose.font/font/). |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Декодирует Gid в Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор [Type1](../) — это имя глифа, экземпляр класса ([GlyphStringId](../)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Возвращает GlyphId для Unicode. Или notdef, если шрифт не содержит глифа для данного Unicode. Glyph id — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор [Type1](../) — это имя глифа, экземпляр класса ([GlyphStringId](../)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([GlyphUInt32Id](../)). |
## См. также

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Class [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* Namespace [Aspose::Font::Type1](../)
* Library [Aspose.Font for C++](../../)
