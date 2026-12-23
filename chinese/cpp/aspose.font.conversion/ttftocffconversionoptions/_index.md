---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions 类"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions 类。表示在 C++ 中将 TrueType 字体转换为 CFF 格式的选项。"
type: docs
weight: 300
url: /zh/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


表示将 TrueType 字体转换为 CFF 格式的选项。

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | 指定在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。如果为空，则使用原始 TrueType 字体的名称。 |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | 指定在将 TrueType 字体转换为 CFF 时是否生成 CID 键控 CFF 字体。如果 **true**，则生成 CID 键控 CFF 字体，允许保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果 **false**，则生成普通 CFF 字体，允许保留编码信息，但将已编码的字形数量限制为 255。默认值为 true。 |
| [get_Ordering](./get_ordering/)() const | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 "Identity"。 |
| [get_Registry](./get_registry/)() const | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 "Adobe"。 |
| [get_Supplement](./get_supplement/)() const | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 0。 |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | 在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。默认使用 [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) 选项。 |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | 指定在将 TrueType 字体转换为 CFF 时创建的 CFF 字体的名称。如果为空，则使用原始 TrueType 字体的名称。 |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | 指定在将 TrueType 字体转换为 CFF 时是否生成 CID 键控 CFF 字体。如果 **true**，则生成 CID 键控 CFF 字体，允许保留原始 TrueType 字体中最多 65,535 个字形，但不包含编码信息。如果 **false**，则生成普通 CFF 字体，允许保留编码信息，但将已编码的字形数量限制为 255。默认值为 true。 |
| [set_Ordering](./set_ordering/)(const System::String\&) | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Ordering 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 "Identity"。 |
| [set_Registry](./set_registry/)(const System::String\&) | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Registry 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 "Adobe"。 |
| [set_Supplement](./set_supplement/)(int32_t) | 指定生成的 CID 键控 CFF 字体的 ROS（Registry、Ordering、Supplement）运算符的 Supplement 组件。仅当 [GenerateCIDKeyedFont](../) 设置为 **true** 时使用此值。默认值为 0。 |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | 在将字体从 TTF 转换为 CFF 格式时用于更新 CFF String INDEX 结构中字符串的策略。默认使用 [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) 选项。 |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## 另请参阅

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
