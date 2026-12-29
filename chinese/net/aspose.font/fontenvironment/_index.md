---
title: "类 FontEnvironment"
second_title: "Aspose.Font for .NET API 参考"
description: "Aspose.Font.FontEnvironment 类。提供有关当前环境和平台的信息。"
type: docs
weight: 330
url: /zh/net/aspose.font/fontenvironment/
---
## FontEnvironment class

提供有关当前环境和平台的信息。

```csharp
public class FontEnvironment
```

## 属性

| 名称 | 描述 |
| --- | --- |
| static [Current](../../aspose.font/fontenvironment/current/) { get; } | 获取当前环境。 |
| [CurrentPlatformId](../../aspose.font/fontenvironment/currentplatformid/) { get; } | 获取当前平台 ID。 |
| [FontSpecificEncodings](../../aspose.font/fontenvironment/fontspecificencodings/) { get; } | 存储面向使用者的字体的特定编码。例如，PDF 文档使用 Adobe Symbol 和 ZapfDingbats 特定编码。 |
| [Strictness](../../aspose.font/fontenvironment/strictness/) { get; set; } | 某些字体可能包含意外数据、未指定的特性，或可能被粗略裁剪。对于希望在不考虑字体可能不足的情况下打开任何字体的使用者，建议使用宽容设置。字体内部结构不保证一致。对于希望打开大多数有效且可靠字体的使用者，建议使用严格设置。 |
| static [CffCommonFontsSettings](../../aspose.font/fontenvironment/cffcommonfontssettings/) { get; } | 适用于 CFF 字体的通用设置。 |

### 另请参阅

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


