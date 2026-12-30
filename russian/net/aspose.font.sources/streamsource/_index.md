---
title: "Класс StreamSource"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.Sources.StreamSource. Определяет способ получения файлового потока при необходимости"
type: docs
weight: 790
url: /ru/net/aspose.font.sources/streamsource/
---
## StreamSource class

Определяет способ получения файлового потока, когда он необходим.

```csharp
public abstract class StreamSource
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [StreamSource](streamsource/)() | Инициализирует экземпляр источника потока. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Получает или задает смещение внутри источника. |

## Методы

| Имя | Описание |
| --- | --- |
| abstract [Clone](../../aspose.font.sources/streamsource/clone/)() | Клонирует объект источника потока. |
| abstract [GetFontStream](../../aspose.font.sources/streamsource/getfontstream/)() | Возвращает поток шрифта. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Наследники могут предотвратить закрытие потока. Возвращает true, если источник потока хочет, чтобы поток был закрыт после использования. В противном случае возвращает false. |

### См. также

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


