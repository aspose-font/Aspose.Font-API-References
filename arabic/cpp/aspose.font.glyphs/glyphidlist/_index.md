---
title: "الفئة Aspose::Font::Glyphs::GlyphIdList"
linktitle: "GlyphIdList"
second_title: "Aspose.Font لـ C++"
description: "الفئة Aspose::Font::Glyphs::GlyphIdList. تمثّل قائمة معرّفات القوالب في C++."
type: docs
weight: 700
url: /ar/cpp/aspose.font.glyphs/glyphidlist/
---
## GlyphIdList class


يمثل قائمة معرفات الحروف.

```cpp
class GlyphIdList : public System::Collections::Generic::List<System::SharedPtr<GlyphId>>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Add](./add/)(const System::SharedPtr\<GlyphId\>\&) override | يضيف معرف الحرف إلى القائمة. |
| [Clear](./clear/)() override | يمسح القائمة. |
| [Contains](./contains/)(const System::SharedPtr\<GlyphId\>\&) const override | يرجع true في حال وجود معرف الحرف في القائمة. |
| [idx_get](./idx_get/)(int32_t) const override | يرجع معرف الحرف حسب الفهرس. |
| [Remove](./remove/)(const System::SharedPtr\<GlyphId\>\&) override | يزيل معرف الحرف من القائمة. |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | تعيين الوسيط n'th للقالب إلى مؤشر ضعيف (بدلاً من مشترك). يسمح بتبديل المؤشرات في الحاويات إلى الوضع الضعيف. |
## انظر أيضًا

* Class [List](../../system.collections.generic/list/)
* Namespace [Aspose::Font::Glyphs](../)
* Library [Aspose.Font for C++](../../)
