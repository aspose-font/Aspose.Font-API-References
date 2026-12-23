---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont 方法"
linktitle: "get_GenerateCIDKeyedFont"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont 方法。指定在将 TrueType 字体转换为 CFF 时是否生成 CID 键控 CFF 字体。如果为 true，则生成 CID 键控 CFF 字体，允许保留原始 TrueType 字体的最多 65,535 个字形，但不包含编码信息。如果为 false，则生成普通 CFF 字体，保留编码信息，但编码字形数量限制为 255。默认值在 C++ 中为 true。"
type: docs
weight: 300
url: /zh/cpp/aspose.font.conversion/ttftocffconversionoptions/get_generatecidkeyedfont/
---
## TtfToCffConversionOptions::get_GenerateCIDKeyedFont method


指定在将 TrueType 字体转换为 CFF 时是否生成 CID-keyed CFF 字体。如果 **true**

, 生成了 CID-keyed CFF 字体，允许保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果 **false**

, 生成了常规 CFF 字体，允许保留编码信息，但将已编码字形的数量限制为 255。默认值为 true。

```cpp
bool Aspose::Font::Conversion::TtfToCffConversionOptions::get_GenerateCIDKeyedFont() const
```

## 另请参阅

* Class [TtfToCffConversionOptions](../)
* Namespace [Aspose::Font::Conversion](../../)
* Library [Aspose.Font for C++](../../../)
