---
title: "Класс ByteContentStreamSource"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Sources.ByteContentStreamSource. Представляет источник потока, основанный на контентном потоке"
type: docs
weight: 750
url: /ru/net/aspose.font.sources/bytecontentstreamsource/
---
## ByteContentStreamSource class

Представляет источник потока, основанный на контентном потоке.

```csharp
public class ByteContentStreamSource : StreamSource
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ByteContentStreamSource](bytecontentstreamsource/)(byte[]) | Инициализирует новый объект `ByteContentStreamSource`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Получает или задает смещение внутри источника. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../aspose.font.sources/bytecontentstreamsource/clone/)() | Клонирует объект ByteContentStreamSource. |
| override [GetFontStream](../../aspose.font.sources/bytecontentstreamsource/getfontstream/)() | Возвращает поток файла шрифта. Не забудьте закрыть поток после использования. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Наследники могут предотвратить закрытие потока. Возвращает true, если источник потока хочет, чтобы поток был закрыт после использования. В противном случае возвращает false. |

### См. также

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


