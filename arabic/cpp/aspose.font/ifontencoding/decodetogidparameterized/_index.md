---
title: "Aspose::Font::IFontEncoding::DecodeToGidParameterized طريقة"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::IFontEncoding::DecodeToGidParameterized طريقة. طريقة فك تشفير معلماتية في C++."
type: docs
weight: 200
url: /ar/cpp/aspose.font/ifontencoding/decodetogidparameterized/
---
## IFontEncoding::DecodeToGidParameterized method


طريقة فك تشفير معلمة.

```cpp
virtual System::SharedPtr<Glyphs::GlyphId> Aspose::Font::IFontEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode)=0
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | تنفيذ واجهة [IEncodingParameters](../../iencodingparameters/). |
| charCode | uint32_t | رمز الحرف للحصول على معرف الشكل. |

### ReturnValue

معرف الحرف المرتبط برمز الحرف الممرّر.
## ملاحظات


بعض أنواع الخطوط يمكن أن تحتوي على خوارزميات/خرائط ترميز متعددة. لذا، تُستخدم واجهة [IEncodingParameters](../../iencodingparameters/) لإنشاء معلمات ترميز الخط الفعلية.

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../iencodingparameters/)
* Class [IFontEncoding](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
