---
title: "فئة Aspose::Font::AssemblyConstants"
linktitle: "AssemblyConstants"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::AssemblyConstants. تُعرّف الثوابت التي تشارك في فحص الترخيص للمكوّن. كانت تُعرّف هذه الثوابت مباشرة كسمات تجميع، لكنني نقلتها إلى فئة منفصلة لأن إطار .NET Compact Framework لا يسمح بالوصول إلى سمات التجميع. الآن يستخدم كود الترخيص عند تجميعه لإطار .NET Compact Framework هذه الثوابت بدلاً من سمات التجميع في C++."
type: docs
weight: 100
url: /ar/cpp/aspose.font/assemblyconstants/
---
## AssemblyConstants class


يحدد الثوابت التي تشارك في فحص الترخيص للمكوّن. كانت هذه تُعرّف مباشرةً كـassembly attributes، لكنني نقلتها إلى فئة منفصلة لأنني في .NET Compact Framework لا أستطيع الوصول إلى assembly attributes. الآن يستخدم رمز الترخيص عند تجميعه لـ .NET Compact Framework هذه الثوابت بدلاً من assembly attributes.

```cpp
class AssemblyConstants
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AssemblyConstants](./assemblyconstants/)() |  |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Family](./family/) |  |
| static [Platform](./platform/) |  |
| static [Product](./product/) | يُستخدم هذا بواسطة كود الترخيص **Aspose** للتحقق من أن الترخيص مخصص للمنتج الصحيح. |
| static [ReleaseDate](./releasedate/) | يُستخدم هذا بواسطة كود الترخيص **Aspose** للتحقق من انتهاء الاشتراك. تحتاج إلى ضبطه على التاريخ الذي تنشر فيه إصدارًا أو تصحيحًا سريعًا. |
| static [Title](./title/) |  |
| static [Version](./version/) | إصدار التجميع. |
## انظر أيضًا

* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
