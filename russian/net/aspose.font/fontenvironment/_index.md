---
title: "Класс FontEnvironment"
second_title: "Справочник API Aspose.Font для .NET"
description: "Класс Aspose.Font.FontEnvironment. Предоставляет информацию о текущей среде и платформе"
type: docs
weight: 330
url: /ru/net/aspose.font/fontenvironment/
---
## FontEnvironment class

Предоставляет информацию о текущей среде и платформе.

```csharp
public class FontEnvironment
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [Current](../../aspose.font/fontenvironment/current/) { get; } | Получает текущую среду. |
| [CurrentPlatformId](../../aspose.font/fontenvironment/currentplatformid/) { get; } | Получает текущий идентификатор платформы. |
| [FontSpecificEncodings](../../aspose.font/fontenvironment/fontspecificencodings/) { get; } | Хранит специфические кодировки для шрифтов, учитывающих потребителя. Например, PDF‑документы используют специфические кодировки Adobe Symbol и ZapfDingbats. |
| [Strictness](../../aspose.font/fontenvironment/strictness/) { get; set; } | Некоторые шрифты могут содержать неожиданные данные, неуказанные функции или быть сильно обрезанными. Настройка tolerant рекомендуется для потребителей, желающих открыть любой шрифт независимо от возможных недостатков шрифта. Внутренние структуры шрифта не гарантируют согласованность. Настройка strict рекомендуется для потребителей, желающих открывать в основном корректные и надёжные шрифты. |
| static [CffCommonFontsSettings](../../aspose.font/fontenvironment/cffcommonfontssettings/) { get; } | Настройки, общие для шрифтов CFF. |

### См. также

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


