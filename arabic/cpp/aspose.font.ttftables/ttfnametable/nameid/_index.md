---
title: "Aspose::Font::TtfTables::TtfNameTable::NameId enum"
linktitle: "NameId"
second_title: "Aspose.Font لـ C++"
description: "Aspose::Font::TtfTables::TtfNameTable::NameId enum. يمثل NameId في C++."
type: docs
weight: 1600
url: /ar/cpp/aspose.font.ttftables/ttfnametable/nameid/
---
## NameId enum


يمثل [NameId](./).

```cpp
enum class NameId : uint16_t
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| CopyrightNotice | 0 | 0 إشعار حقوق النشر. |
| FontFamily | 1 | 1 [Font](../../../aspose.font/font/) Family. هذه السلسلة هي اسم عائلة [Font](../../../aspose.font/font/) الذي يراه المستخدم على منصات ماك. |
| FontSubfamily | 2 | 2 [Font](../../../aspose.font/font/) Subfamily. هذه السلسلة هي عائلة [Font](../../../aspose.font/font/) التي يراها المستخدم على منصات ماك. |
| UniqueFontId | 3 | 3 تعريف فريد للفئة الفرعية (مواصفات Apple). 3 معرف فريد لـ [Font](../../../aspose.font/font/) (مواصفات MS). |
| FullName | 4 | 4 الاسم الكامل لـ [Font](../../../aspose.font/font/). |
| Version | 5 | 5 نسخة جدول الأسماء. |
| PostScriptName | 6 | 6 اسم PostScript لـ [Font](../../../aspose.font/font/). ملاحظة: قد يحتوي [Font](../../../aspose.font/font/) على اسم PostScript واحد فقط ويجب أن يكون هذا الاسم ASCII. |
| TrademarkNotice | 7 | 7 إشعار العلامة التجارية. |
| ManufacturerName | 8 | 8 اسم الشركة المصنعة. |
| DesignerName | 9 | 9 المصمم؛ اسم المصمم للخط. |
| الوصف | 10 | 10 الوصف؛ وصف الخط. يمكن أن يحتوي على معلومات الإصدار، توصيات الاستخدام، التاريخ، الميزات، وما إلى ذلك. |
| UrlVendor | 11 | 11 عنوان URL لبائع [Font](../../../aspose.font/font/) (مع البروتوكول، مثال: [http://](http://)، [ftp://](ftp://)). إذا تم تضمين رقم تسلسلي فريد في عنوان URL، يمكن استخدامه لتسجيل [Font](../../../aspose.font/font/). |
| UrlDesigner | 12 | 12 عنوان URL لمصمم [Font](../../../aspose.font/font/) (مع البروتوكول، مثال: [http://](http://)، [ftp://](ftp://)) |
| LicenseDescription | 13 | 13 وصف [License](../../../aspose.font/license/); وصف لكيفية الاستخدام القانوني للـ [Font](../../../aspose.font/font/)، أو سيناريوهات مثال مختلفة للاستخدام المرخص. يجب كتابة هذا الحقل بلغة بسيطة، لا بصياغة قانونية. |
| LicenseInfoUrl | 14 | 14 عنوان URL لمعلومات [License](../../../aspose.font/license/)، حيث يمكن العثور على معلومات ترخيص إضافية. |
| PreferredFamily | 16 | 15 محجوز 16 العائلة المفضلة (لـ Windows فقط)؛ في Windows، يُعرض اسم العائلة في قائمة [Font](../../../aspose.font/font/); يُقدم اسم الفئة الفرعية كاسم النمط. لأسباب تاريخية، احتوت عائلات [Font](../../../aspose.font/font/) على حد أقصى من أربعة أنماط، لكن مصممي [Font](../../../aspose.font/font/) قد يجمعون أكثر من أربعة خطوط في عائلة واحدة. تسمح معرفات العائلة المفضلة والفئة الفرعية المفضلة لمصممي [Font](../../../aspose.font/font/) بتضمين تجميعات العائلة/الفئة الفرعية المفضلة. تكون هذه المعرفات موجودة فقط إذا كانت مختلفة عن المعرفين 1 و2. |
| PreferredSubfamily | 17 | 17 الفئة الفرعية المفضلة (لـ Windows فقط)؛ في Windows، يُعرض اسم العائلة في قائمة [Font](../../../aspose.font/font/); يُقدم اسم الفئة الفرعية كاسم النمط. لأسباب تاريخية، احتوت عائلات [Font](../../../aspose.font/font/) على حد أقصى من أربعة أنماط، لكن مصممي [Font](../../../aspose.font/font/) قد يجمعون أكثر من أربعة خطوط في عائلة واحدة. تسمح معرفات العائلة المفضلة والفئة الفرعية المفضلة لمصممي [Font](../../../aspose.font/font/) بتضمين تجميعات العائلة/الفئة الفرعية المفضلة. تكون هذه المعرفات موجودة فقط إذا كانت مختلفة عن المعرفين 1 و2. |
| CompatibleFull | 18 | 18 الاسم الكامل المتوافق (لـ Macintosh فقط)؛ على Macintosh، يُنشأ اسم القائمة باستخدام مورد [Font](../../../aspose.font/font/). عادةً ما يتطابق هذا مع الاسم الكامل. إذا أردت أن يظهر اسم الـ [Font](../../../aspose.font/font/) بشكل مختلف عن الاسم الكامل، يمكنك إدراج الاسم الكامل المتوافق في المعرف 18. لا يستخدم نظام Mac OS هذا الاسم نفسه، لكنه قد يُستَخدم من قبل مطوري التطبيقات (مثال: Adobe). |
| SampleText | 19 | 19 نص عينة. يمكن أن يكون هذا اسم الـ [Font](../../../aspose.font/font/)، أو أي نص آخر يعتقد المصمم أنه أفضل نص عينة لعرض مظهر الـ [Font](../../../aspose.font/font/). |
| PostScriptCID | 20 | وجوده في الخط يعني أن nameID 6 يحتوي على اسم خط PostScript يُقصد استخدامه مع استدعاء “composefont” لتفعيل الخط في مفسّر PostScript. |
| WwsFamilyName | 21 | يُستخدم لتوفير اسم عائلة متوافق مع WWS في حال لم تتطابق الإدخالات للمعرفين 16 و17 مع نموذج WWS. |
| WwsSubfamilyName | 22 | يُستخدم بالاشتراك مع المعرف 21، هذا المعرف يوفر اسم فئة فرعية متوافق مع **WWS** (يعكس فقط خصائص الوزن والعرض والانحدار) في حال لم تتطابق الإدخالات للمعرفين 16 و17 مع نموذج **WWS**. |
| LightBackground | 23 | هذا المعرف، إذا استُخدم في مصفوفة تسميات لوحة الألوان في جدول CPAL، يحدد أن لوحة الألوان المقابلة في جدول CPAL مناسبة للاستخدام مع الخط عند عرضه على خلفية فاتحة مثل الأبيض. |
| DarkBackground | 24 | هذا المعرف، إذا استُخدم في مصفوفة تسميات لوحة الألوان في جدول CPAL، يحدد أن لوحة الألوان المقابلة في جدول CPAL مناسبة للاستخدام مع الخط عند عرضه على خلفية داكنة مثل الأسود. |
| VariationsPostScriptNamePrefix | 25 | إذا كان موجودًا في خط متغير، قد يُستخدم كبادئة للعائلة في خوارزمية إنشاء اسم PostScript للخطوط المتغيرة. |

## انظر أيضًا

* Class [TtfNameTable](../)
* Namespace [Aspose::Font::TtfTables](../../)
* Library [Aspose.Font for C++](../../../)
