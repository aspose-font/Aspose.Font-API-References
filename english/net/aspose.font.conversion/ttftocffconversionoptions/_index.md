---
title: Class TtfToCffConversionOptions
second_title: Aspose.Font for .NET API Reference
description: Aspose.Font.Conversion.TtfToCffConversionOptions class. Represents options for converting a TrueType font to CFF format
type: docs
weight: 180
url: /net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Represents options for converting a TrueType font to CFF format.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Constructors

| Name | Description |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | The default constructor. |

## Properties

| Name | Description |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Specifies the name of the CFF font created when converting a TrueType font to CFF. If empty, the name of the original TrueType font is used. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Specifies whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. If `true`, a CID-keyed CFF font is generated, allowing up to 65,535 glyphs from the original TrueType font to be preserved, but without encoding information. If `false`, a regular CFF font is generated, allowing encoding information to be preserved, but limiting the number of encoded glyphs to 255. The default value is true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Specifies the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) is set to `true`. The default value is "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Specifies the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) is set to `true`. The default value is "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Specifies the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) is set to `true`. The default value is 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. The SearchForDuplicates option is used by default. |

### See Also

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


