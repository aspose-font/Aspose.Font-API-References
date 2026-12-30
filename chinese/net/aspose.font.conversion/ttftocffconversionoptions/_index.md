---
title: "类 TtfToCffConversionOptions"
second_title: "Aspose.Font for .NET API 参考"
description: "Aspose.Font.Conversion.TtfToCffConversionOptions 类。表示将 TrueType 字体转换为 CFF 格式的选项。"
type: docs
weight: 180
url: /zh/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

表示将 TrueType 字体转换为 CFF 格式的选项。

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | 默认构造函数。 |

## 属性

| 名称 | 描述 |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | 指定在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。如果为空，则使用原始 TrueType 字体的名称。 |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | 指定在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。如果 `true`，则生成 CID-keyed CFF 字体，允许保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果 `false`，则生成普通 CFF 字体，保留编码信息，但编码字形的数量限制为 255。默认值为 true。 |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | 指定生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。仅在 [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) 设置为 `true` 时使用此值。默认值为 "Identity"。 |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | 指定生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。仅在 [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) 设置为 `true` 时使用此值。默认值为 "Adobe"。 |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | 指定生成的 CID-keyed CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。仅在 [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) 设置为 `true` 时使用此值。默认值为 0。 |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | 在将字体从 TTF 转换为 CFF 格式时，用于更新 CFF String INDEX 结构中字符串的策略。默认使用 SearchForDuplicates 选项。 |

### 另请参阅

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


