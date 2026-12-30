---
title: "IFontEncoding.DecodeToGidParameterized"
second_title: "Справочник API Aspose.Font для .NET"
description: "Метод IFontEncoding. Параметризованный метод декодирования. Некоторые типы шрифтов могут иметь несколько алгоритмов/карт кодирования. Поэтому интерфейс IEncodingParameters используется для создания конкретных параметров кодирования шрифта."
type: docs
weight: 20
url: /ru/net/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding.DecodeToGidParameterized method

Параметризованный метод декодирования. Некоторые типы шрифтов могут иметь несколько алгоритмов/карт кодирования. Поэтому интерфейс [`IEncodingParameters`](../../iencodingparameters/) используется для создания конкретных параметров кодирования шрифта.

```csharp
public GlyphId DecodeToGidParameterized(IEncodingParameters parameters, uint charCode)
```

| Параметр | Тип | Описание |
| --- | --- | --- |
| parameters | IEncodingParameters | Реализация интерфейса [`IEncodingParameters`](../../iencodingparameters/). |
| charCode | UInt32 | Код символа для получения идентификатора глифа. |

### Возвращаемое значение

Идентификатор глифа, связанный с переданным кодом символа.

### См. также

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IEncodingParameters](../../iencodingparameters/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


