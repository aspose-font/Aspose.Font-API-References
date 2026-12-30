---
title: "Интерфейс IFontEncoding"
second_title: "Справочник API Aspose.Font для .NET"
description: "Интерфейс Aspose.Font.IFontEncoding. Определяет интерфейс для кодирования шрифтов"
type: docs
weight: 530
url: /ru/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Определяет интерфейс для кодирования шрифтов.

```csharp
public interface IFontEncoding
```

## Методы

| Имя | Описание |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Декодирует код символа и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . Примечание: код символа не обязательно является юникодом. Код символа — это индекс символа в таблице кодирования шрифта "table". |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Параметризованный метод декодирования. Некоторые типы шрифтов могут иметь несколько алгоритмов/карт кодирования. Поэтому интерфейс [`IEncodingParameters`](../iencodingparameters/) используется для создания конкретных параметров кодирования шрифта. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Кодирует глиф. Для шрифтов TTF код символа является юникодом. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Декодирует Gid в Unicode. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Декодирует юникод и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — это имя глифа, экземпляр класса ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) . Идентификатор TTF — это целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) . |

### См. также

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


