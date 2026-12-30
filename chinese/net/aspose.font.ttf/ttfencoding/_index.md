---
title: "类 TtfEncoding"
second_title: "Aspose.Font for .NET API 参考"
description: "Aspose.Font.Ttf.TtfEncoding 类。表示 TTF 字体编码。"
type: docs
weight: 890
url: /zh/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

表示 TTF 字体的编码。

```csharp
public class TtfEncoding : IFontEncoding
```

## 方法

| 名称 | 描述 |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | TTF 字体的 DecodeToGlyphId 实现会查找 Unicode 表并返回对应 Unicode 字符的字形 ID。字形 ID 是字形的唯一编号，取决于字体类型。例如：Type1 的 ID 是字形名称，属于 ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) 类的实例。TTF 的 ID 是整数索引，属于 ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) 类的实例。 |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | 参数化版本允许使用特定的 CMap 表（非 Unicode）。 |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | 对字形进行编码。对于 TTF 字体，字符码是 Unicode。 |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | 将字形 ID 解码为 Unicode。字形 ID 是字形的唯一编号，取决于字体类型。例如：Type1 的 ID 是字形名称，是 ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) 类的实例。TTF 的 ID 是整数索引，是 ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) 类的实例。 |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | 将 Unicode 解码并返回字形 ID。 |

### 另请参阅

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


