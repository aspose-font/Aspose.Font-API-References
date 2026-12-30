---
title: "Класс Version16Dot16"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.TtfCommon.Version16Dot16. Представляет тип данных Version16Dot16."
type: docs
weight: 1010
url: /ru/net/aspose.font.ttfcommon/version16dot16/
---
## Version16Dot16 class

Представляет тип данных Version16Dot16

```csharp
public class Version16Dot16 : ICloneable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Version16Dot16](version16dot16/#constructor)() | Конструктор |
| [Version16Dot16](version16dot16/#constructor_1)(ushort, ushort) | Конструктор |

## Свойства

| Имя | Описание |
| --- | --- |
| [MajorNumber](../../aspose.font.ttfcommon/version16dot16/majornumber/) { get; set; } | Получает или задает основной номер версии. Значение имеет смысл только в шестнадцатеричной нотации, например версия 0.5 для 'maxp' в реальных файлах шрифтов представлена 4 байтами: {0, 0, 80, 0}, что имеет шестнадцатеричное представление 0x00005000. После чтения этой версии из файла шрифта, основные и вспомогательные номера для объекта `Version16Dot16` будут 0 и 20480 соответственно. И эти значения в шестнадцатеричной форме — 0x0000 и 0x5000. |
| [MinorNumber](../../aspose.font.ttfcommon/version16dot16/minornumber/) { get; set; } | Получает или задает вспомогательный номер версии. Значение имеет смысл только в шестнадцатеричной нотации, например версия 0.5 для 'maxp' в реальных файлах шрифтов представлена 4 байтами: {0, 0, 80, 0}, что имеет шестнадцатеричное представление 0x00005000. После чтения этой версии из файла шрифта, основные и вспомогательные номера для объекта `Version16Dot16` будут 0 и 20480 соответственно. И эти значения в шестнадцатеричной форме — 0x0000 и 0x5000. |
| [RawBytes](../../aspose.font.ttfcommon/version16dot16/rawbytes/) { get; } | Получает все необработанные биты номера версии Version16Dot16 в виде массива байтов размером 4 байта. |

## Методы

| Имя | Описание |
| --- | --- |
| virtual [Clone](../../aspose.font.ttfcommon/version16dot16/clone/)() | Создаёт копию объекта `Version16Dot16`. |
| override [ToString](../../aspose.font.ttfcommon/version16dot16/tostring/)() | Возвращает значение версии в виде отформатированной строки. Например, "0.5", "1.1", "3.0" и т.д. |

### См. также

* namespace [Aspose.Font.TtfCommon](../../aspose.font.ttfcommon/)
* assembly [Aspose.Font](../../)


