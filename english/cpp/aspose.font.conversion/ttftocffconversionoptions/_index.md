---
title: Aspose::Font::Conversion::TtfToCffConversionOptions class
linktitle: TtfToCffConversionOptions
second_title: Aspose.Font for C++
description: 'Aspose::Font::Conversion::TtfToCffConversionOptions class. Represents options for converting a TrueType font to CFF format in C++.'
type: docs
weight: 300
url: /cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


Represents options for converting a TrueType font to CFF format.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Methods

| Method | Description |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Specifies the name of the CFF font created when converting a TrueType font to CFF. If empty, the name of the original TrueType font is used. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Specifies whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. If **true**

, a CID-keyed CFF font is generated, allowing up to 65,535 glyphs from the original TrueType font to be preserved, but without encoding information. If **false**

, a regular CFF font is generated, allowing encoding information to be preserved, but limiting the number of encoded glyphs to 255. The default value is true. |
| [get_Ordering](./get_ordering/)() const | Specifies the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is "Identity". |
| [get_Registry](./get_registry/)() const | Specifies the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is "Adobe". |
| [get_Supplement](./get_supplement/)() const | Specifies the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | Strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. The [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) option is used by default. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Specifies the name of the CFF font created when converting a TrueType font to CFF. If empty, the name of the original TrueType font is used. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Specifies whether to generate a CID-keyed CFF font when converting a TrueType font to CFF. If **true**

, a CID-keyed CFF font is generated, allowing up to 65,535 glyphs from the original TrueType font to be preserved, but without encoding information. If **false**

, a regular CFF font is generated, allowing encoding information to be preserved, but limiting the number of encoded glyphs to 255. The default value is true. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Specifies the Ordering component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Specifies the Registry component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Specifies the Supplement component of the ROS (Registry, Ordering, Supplement) operator for the generated CID-keyed CFF font. This value is used only when [GenerateCIDKeyedFont](../) is set to **true**

. The default value is 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | Strategy that used for updating strings in the CFF String INDEX structure when converting font from TTF to CFF format. The [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) option is used by default. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## See Also

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
