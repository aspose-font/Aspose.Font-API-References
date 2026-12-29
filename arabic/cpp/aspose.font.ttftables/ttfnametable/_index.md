---
title: "Aspose::Font::TtfTables::TtfNameTable فئة"
linktitle: "TtfNameTable"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::TtfTables::TtfNameTable. يمثل جدول \"name\" لملف TTF Font بلغة C++."
type: docs
weight: 1300
url: /ar/cpp/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class


يمثل جدول "name" لملف TTF [Font](../../aspose.font/font/).

```cpp
class TtfNameTable : public Aspose::Font::TtfTables::TtfTableBase
```

## Nested classes

* Class [NameRecord](./namerecord/)
## Enums

| تعداد | الوصف |
| --- | --- |
| [MacLanguageId](./maclanguageid/) | تعداد معرف لغة منصة Macintosh. |
| [MacPlatformSpecificId](./macplatformspecificid/) | يمثل تعداد PlatformSpecificId لمنصة Macintosh. |
| [MSLanguageId](./mslanguageid/) | تعداد معرف لغة منصة Microsoft. |
| [MSPlatformSpecificId](./msplatformspecificid/) | يمثل تعداد PlatformSpecificId لمنصة Microsoft. |
| [NameId](./nameid/) | يمثل [NameId](./nameid/). |
| [PlatformId](./platformid/) | يمثل تعداد [PlatformId](./platformid/). |
| [UnicodePlatformSpecificId](./unicodeplatformspecificid/) | يمثل تعداد منصة Unicode المحدد. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddMultiLanguageNames](./addmultilanguagenames/)(const System::SharedPtr\<MultiLanguageString\>\&, TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | يستخرج جميع السلاسل متعددة اللغات من الكائن *mlNames* الممرّر ويُنشئ بنية [NameRecord](./namerecord/) المقابلة لكل سلسلة مستخرجة باستخدام المعلمات الممرّرة *platformId* و *platformSpecificId* و *nameId*. تُستخرج قيمة الحقل languageID من الكائن *mlNames*. يُضاف السجل الذي تم إنشاؤه حديثًا إلى الجدول. إذا تم العثور على سجل يتطابق مع السجل المُنشأ حديثًا بحسب الحقول platformID و platformSpecificID و nameID و langugeId، فلن يُضاف السجل الجديد وسيتم تحديث بيانات السلسلة فقط للسجل الموجود. |
| [AddName](./addname/)(TtfNameTable::NameId, TtfNameTable::PlatformId, int32_t, int32_t, const System::String\&) | يضيف مدخلاً إلى الجدول. فئة بيانات السلسلة التي سيتم إضافتها محددة بواسطة المعامل *name*. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId) | يحذف جميع السجلات المتعلقة بالمعلمات الممررة. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t) | يحذف جميع السجلات المتعلقة بالمنصة المحددة. |
| [DeleteRecords](./deleterecords/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t) | يحذف السجل/السجلات المتعلقة بالمعلمات المحددة. |
| [DeleteRecordsByNameId](./deleterecordsbynameid/)(TtfNameTable::NameId) | يحذف جميع السجلات المتعلقة بمعامل nameId الممرر. |
| static [get_Tag](./get_tag/)() | يحصل على علامة الجدول. |
| [GetAllNameRecords](./getallnamerecords/)() | يعيد جميع هياكل [NameRecord](./namerecord/) من الجدول. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId) | يعيد اسمًا حسب nameId. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId) | يعيد اسمًا حسب nameId باستخدام معرف المنصة الممرر. |
| [GetMultiLanguageNameById](./getmultilanguagenamebyid/)(TtfNameTable::NameId, TtfNameTable::PlatformId, uint16_t) | يعيد اسمًا ككائن من النوع [MultiLanguageString](../../aspose.font/multilanguagestring/). تجمع الطريقة جميع هياكل [NameRecord](./namerecord/) التي تتطابق مع المعلمات الممررة nameId و platformId و platformSpecificId ثم تبني الكائن الناتج بناءً على قائمة هذه الهياكل. |
| [GetNameById](./getnamebyid/)(TtfNameTable::NameId) | يعيد اسمًا حسب nameId إذا وجد، وإلا يُعيد null. |
| [GetNameRecordsByNameId](./getnamerecordsbynameid/)(TtfNameTable::NameId) | يعيد جميع هياكل [NameRecord](./namerecord/) التي يكون حقل [NameId](./nameid/) مساويًا للقيمة *nameId* الممررة. إذا لم تُعثر على سجلات، سيتم إرجاع مصفوفة فارغة. |
| [UpdateName](./updatename/)(TtfNameTable::PlatformId, uint16_t, TtfNameTable::NameId, uint16_t, const System::String\&) | يُحدّث الاسم في السجل/السجلات المتعلقة بالمنصة المحددة (مجموعة platformId و platformSpecificId)، الفئة (nameId) واللغة (languageId). |
| [UpdateNamesByNameId](./updatenamesbynameid/)(TtfNameTable::NameId, const System::String\&) | يختار جميع السجلات المتعلقة بفئة السلسلة المنطقية، المحددة بواسطة المعامل nameId، ويُحدّث حقل الاسم (بيانات السلسلة) في هذه السجلات. الحقول المتعلقة بالمنصة (platformID، معرف الترميز الخاص بالمنصة) واللغة (Language ID) لا تتأثر بهذه الطريقة. يتم استبدال بيانات السلسلة الخاصة بالاسم فقط باسم جديد. استخدم هذه الطريقة بحذر، لأنها ستحل محل الأسماء الأصلية لجميع المنصات واللغات المرتبطة بـ nameId. قد يتسبب ذلك في حدوث تعارضات في الحالات التي كان فيها للأسماء الأصلية قيم مختلفة، لأن عملية الاستبدال تغير جميع هذه القيم إلى قيمة واحدة جديدة. وقد يكون لهذه القيمة الجديدة عدم اتساق منطقي مع بعض المنصات واللغات. هذه الطريقة مفيدة في الحالات التي يكون فيها الاسم الأصلي له تمثيل واحد لجميع المنصات واللغات، على سبيل المثال عندما تكون بيانات سلسلة الاسم باللغة الإنجليزية. |
## انظر أيضًا

* Class [TtfTableBase](../ttftablebase/)
* Namespace [Aspose::Font::TtfTables](../)
* Library [Aspose.Font for C++](../../)
