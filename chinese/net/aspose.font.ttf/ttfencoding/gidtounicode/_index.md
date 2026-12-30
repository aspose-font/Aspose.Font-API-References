---
title: "TtfEncoding.GidToUnicode"
second_title: "Aspose.Font for .NET API 参考"
description: "TtfEncoding 方法。将字形 id 解码为 unicode。字形 id 是针对特定字体类型的唯一编号。例如，Type1 的 id 是 GlyphStringId 类的字形名称实例。TTF 的 id 是 GlyphUInt32Id 类的整数索引实例。"
type: docs
weight: 40
url: /zh/net/aspose.font.ttf/ttfencoding/gidtounicode/
---
## TtfEncoding.GidToUnicode method

将字形 id 解码为 unicode。字形 id 是针对特定字体类型的唯一编号。例如：Type1 的 id 是字形名称，([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) 类的实例。TTF 的 id 是整数索引，([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) 类的实例。

```csharp
public uint GidToUnicode(GlyphId glyphId)
```

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| glyphId | GlyphId | 要解码的符号的字形标识符。 |

### 返回值

传入的字形 id 对应的 Unicode 值。

### 另请参阅

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


