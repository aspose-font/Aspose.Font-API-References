---
title: "类 TtfHeadTable"
second_title: "Aspose.Font for .NET API 参考"
description: "Aspose.Font.TtfTables.TtfHeadTable 类。表示 TTF 字体文件的 head 表"
type: docs
weight: 1130
url: /zh/net/aspose.font.ttftables/ttfheadtable/
---
## TtfHeadTable class

表示 TTF 字体文件中的 "head" 表。

```csharp
public class TtfHeadTable : TtfTableBase
```

## 属性

| 名称 | 描述 |
| --- | --- |
| [CheckSumAdjustment](../../aspose.font.ttftables/ttfheadtable/checksumadjustment/) { get; } | 获取 uint32 checkSumAdjustment。计算方法：先将其设为 0，计算 'head' 表的校验和并放入表目录，随后将整个字体以 uint32 方式求和，然后存储 B1B0AFBA - 求和结果。'head' 表的校验和不会错误，结果是可以接受的。 |
| [Created](../../aspose.font.ttftables/ttfheadtable/created/) { get; } | 获取 longDateTime 创建的国际日期。 |
| [Flags](../../aspose.font.ttftables/ttfheadtable/flags/) { get; } | 获取 uint16 标志。 |
| [FontDirectionHint](../../aspose.font.ttftables/ttfheadtable/fontdirectionhint/) { get; } | 获取 int16 fontDirectionHint。0 混合方向字形；1 仅强左到右字形；2 同 1 但也包含中性字形；-1 仅强右到左字形；-2 同 -1 但也包含中性字形。 |
| [FontRevision](../../aspose.font.ttftables/ttfheadtable/fontrevision/) { get; } | 获取由字体制造商设置的固定 fontRevision。 |
| [GlyphDataFormat](../../aspose.font.ttftables/ttfheadtable/glyphdataformat/) { get; } | 获取 int16 glyphDataFormat，当前格式为 0。 |
| [IndexToLocFormat](../../aspose.font.ttftables/ttfheadtable/indextolocformat/) { get; } | 获取 int16 indexToLocFormat，短偏移为 0，长偏移为 1。 |
| [LowestRecPPEM](../../aspose.font.ttftables/ttfheadtable/lowestrecppem/) { get; } | 获取 uint16 lowestRecPPEM，最小可读像素尺寸。 |
| [MacStyle](../../aspose.font.ttftables/ttfheadtable/macstyle/) { get; } | 获取 uint16 macStyle。 |
| [MagicNumber](../../aspose.font.ttftables/ttfheadtable/magicnumber/) { get; } | 获取 uint32 magicNumber，设置为 0x5F0F3CF5。 |
| [Modified](../../aspose.font.ttftables/ttfheadtable/modified/) { get; } | 获取 longDateTime，修改的国际日期。 |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | 获取相对于 sfnt 开始的偏移量。 |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | 指向 TTF 表仓库的引用。 |
| [UnitsPerEM](../../aspose.font.ttftables/ttfheadtable/unitsperem/) { get; } | 获取 uint16 unitsPerEm，范围从 64 到 16384。 |
| [Version](../../aspose.font.ttftables/ttfheadtable/version/) { get; } | 如果（版本 1.0），固定版本 0x00010000。 |
| [XMax](../../aspose.font.ttftables/ttfheadtable/xmax/) { get; } | 获取所有字形边界框的 FWord xMax。 |
| [XMin](../../aspose.font.ttftables/ttfheadtable/xmin/) { get; } | 获取所有字形边界框的 FWord xMin。 |
| [YMax](../../aspose.font.ttftables/ttfheadtable/ymax/) { get; } | 获取所有字形边界框的 FWord yMax。 |
| [YMin](../../aspose.font.ttftables/ttfheadtable/ymin/) { get; } | 获取所有字形边界框的 FWord yMin。 |
| static [Tag](../../aspose.font.ttftables/ttfheadtable/tag/) { get; } | 获取表标签。 |

### 另请参阅

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


