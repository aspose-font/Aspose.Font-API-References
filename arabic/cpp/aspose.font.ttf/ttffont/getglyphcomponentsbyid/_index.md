---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById طريقة"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById طريقة. يحصل على حرف بواسطة معرف الحرف الممرَّر ويملأ القائمة الممرَّرة لمعرفات الحروف بمكونات هذا الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. يمكن أن يكون معرف حرف خط TTF مثالاً على الفئة (GlyphStringId) أو الفئة (GlyphUInt32Id). دعم توجيه الحروف بالاسم (سلسلة) للخطوط TTF عبر تعيين جدول Post. في حالة وجود خط CFF داخل، تُستخدم هياكل CFF لتوجيه الحروف بالاسم في C++."
type: docs
weight: 1900
url: /ar/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


يحصل على حرف بواسطة معرف الحرف الممرَّر ويملأ القائمة الممرَّرة لمعرفات الحروف بمكونات هذا الحرف. معرف الحرف هو رقم فريد لحرف، يعتمد على نوع الخط. يمكن أن يكون معرف حرف خط TTF [Font](../../../aspose.font/font/) مثالاً على الفئة ([GlyphStringId](../)) أو الفئة ([GlyphUInt32Id](../)). دعم توجيه الحروف بالاسم (سلسلة) للخطوط TTF عبر تعيين جدول Post. في حالة وجود [Font](../../../aspose.font/font/) CFF داخل، تُستخدم هياكل CFF لتوجيه الحروف بالاسم.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | معرف الحرف. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | قائمة معرفات الحروف للتعبئة. |
## ملاحظات


يجب تمرير مجموعة فارغة componentsToPopulate التي ستحتوي على قائمة معرفات مكونات الحرف.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


يحصل على حرف بواسطة اسم الحرف الممرّر ويملأ القائمة الممرّرة لمعرفات الحروف بمكونات هذا الحرف.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| glyphName | const System::String\& | اسم الحرف. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | قائمة معرفات الحروف للتعبئة. |
## ملاحظات


يجب تمرير مجموعة فارغة componentsToPopulate التي ستحتوي على قائمة معرفات مكونات الحرف.

## انظر أيضًا

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


يحصل على حرف بواسطة فهرس الحرف الممرّر ويملأ القائمة الممرّرة لمعرفات الحروف بمكونات هذا الحرف.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| id | const uint32_t\& | فهرس الحرف. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | قائمة معرفات الحروف للتعبئة. |
## ملاحظات


يجب تمرير مجموعة فارغة componentsToPopulate التي ستحتوي على قائمة معرفات مكونات الحرف.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
