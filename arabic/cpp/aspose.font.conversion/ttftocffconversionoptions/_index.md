---
title: "فئة Aspose::Font::Conversion::TtfToCffConversionOptions"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Conversion::TtfToCffConversionOptions. تمثل خيارات تحويل خط TrueType إلى تنسيق CFF في C++."
type: docs
weight: 300
url: /ar/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


يمثل خيارات تحويل خط TrueType إلى تنسيق CFF.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | يحدد اسم خط CFF الذي يتم إنشاؤه عند تحويل خط TrueType إلى CFF. إذا كان فارغًا، يُستخدم اسم خط TrueType الأصلي. |
|  | [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | يحدد ما إذا كان سيتم إنشاء خط CFF مرتبط بـ CID عند تحويل خط TrueType إلى CFF. إذا **true** |

, يتم إنشاء خط CFF مرتبط بـ CID، مما يسمح بالحفاظ على ما يصل إلى 65,535 رمزًا من الخط TrueType الأصلي، لكن بدون معلومات الترميز. إذا **false**

, يتم إنشاء خط CFF عادي، مما يسمح بالحفاظ على معلومات الترميز، لكن يحد عدد الرموز المشفرة إلى 255. القيمة الافتراضية هي true. |
|  | [get_Ordering](./get_ordering/)() const | يحدد مكوّن Ordering في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي "Identity". |
|  | [get_Registry](./get_registry/)() const | يحدد مكوّن Registry في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي "Adobe". |
|  | [get_Supplement](./get_supplement/)() const | يحدد مكوّن Supplement في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | استراتيجية تُستخدم لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF. يتم استخدام الخيار [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) بشكل افتراضي. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | يحدد اسم خط CFF الذي يتم إنشاؤه عند تحويل خط TrueType إلى CFF. إذا كان فارغًا، يُستخدم اسم خط TrueType الأصلي. |
|  | [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | يحدد ما إذا كان سيتم إنشاء خط CFF مرتبط بـ CID عند تحويل خط TrueType إلى CFF. إذا **true** |

, يتم إنشاء خط CFF مرتبط بـ CID، مما يسمح بالحفاظ على ما يصل إلى 65,535 رمزًا من الخط TrueType الأصلي، لكن بدون معلومات الترميز. إذا **false**

, يتم إنشاء خط CFF عادي، مما يسمح بالحفاظ على معلومات الترميز، لكن يحد عدد الرموز المشفرة إلى 255. القيمة الافتراضية هي true. |
|  | [set_Ordering](./set_ordering/)(const System::String\&) | يحدد مكوّن Ordering في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي "Identity". |
|  | [set_Registry](./set_registry/)(const System::String\&) | يحدد مكوّن Registry في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي "Adobe". |
|  | [set_Supplement](./set_supplement/)(int32_t) | يحدد مكوّن Supplement في عامل ROS (Registry, Ordering, Supplement) للخط CFF المرتبط بـ CID المُنشأ. يُستخدم هذا القيمة فقط عندما يتم تعيين [GenerateCIDKeyedFont](../) إلى **true** |

. القيمة الافتراضية هي 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | استراتيجية تُستخدم لتحديث السلاسل في بنية CFF String INDEX عند تحويل الخط من تنسيق TTF إلى CFF. يتم استخدام الخيار [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) بشكل افتراضي. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## انظر أيضًا

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
