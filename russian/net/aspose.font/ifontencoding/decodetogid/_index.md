---
title: "IFontEncoding.DecodeToGid"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontEncoding. Декодирует код символа и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например, идентификатор Type1 — имя глифа, экземпляр класса GlyphStringId. Идентификатор TTF — целочисленный индекс, экземпляр класса GlyphUInt32Id. Примечание: код символа не обязательно является юникодом. Код символа — индекс символа в таблице кодировки шрифта."
type: docs
weight: 10
url: /ru/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Декодирует код символа и возвращает идентификатор глифа. Идентификатор глифа — уникальный номер глифа, зависящий от типа шрифта. Например: идентификатор Type1 — имя глифа, экземпляр класса ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) . Идентификатор TTF — целочисленный индекс, экземпляр класса ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) . Примечание: код символа не обязательно является юникодом. Код символа — индекс символа в таблице кодировки шрифта "table".

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| charCode | UInt32 | Код символа для получения идентификатора глифа. |

### Возвращаемое значение

Идентификатор глифа, связанный с переданным charCode.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


