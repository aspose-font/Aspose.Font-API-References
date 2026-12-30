---
title: "Класс FileSystemStreamSource"
second_title: "Справочник API Aspose.Font для .NET"
description: "Aspose.Font.Sources.FileSystemStreamSource class. Представляет потоковый источник, основанный на файловой системе"
type: docs
weight: 760
url: /ru/net/aspose.font.sources/filesystemstreamsource/
---
## FileSystemStreamSource class

Представляет источник потока, основанный на файловой системе.

```csharp
public class FileSystemStreamSource : StreamSource
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [FileSystemStreamSource](filesystemstreamsource/)(string) | Инициализирует новый объект `FileSystemStreamSource`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [FileName](../../aspose.font.sources/filesystemstreamsource/filename/) { get; set; } | Получает или задаёт имя файла. |
| [Offset](../../aspose.font.sources/streamsource/offset/) { get; set; } | Получает или задает смещение внутри источника. |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../aspose.font.sources/filesystemstreamsource/clone/)() | Клонирует объект FileSystemStreamSource. |
| override [GetFontStream](../../aspose.font.sources/filesystemstreamsource/getfontstream/)() | Возвращает поток файла шрифта. Не забудьте закрыть поток после использования. |
| virtual [MustCloseAfterUse](../../aspose.font.sources/streamsource/mustcloseafteruse/)() | Наследники могут предотвратить закрытие потока. Возвращает true, если источник потока хочет, чтобы поток был закрыт после использования. В противном случае возвращает false. |

### См. также

* class [StreamSource](../streamsource/)
* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


