---
title: "System::Drawing::FontFamily فئة"
linktitle: "FontFamily"
second_title: "Aspose.Font لـ C++"
description: "System::Drawing::FontFamily فئة. تمثل مجموعة من الأنماط التي تشترك في تصميم أساسي مشابه. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام operator new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 900
url: /ar/cpp/system.drawing/fontfamily/
---
## FontFamily class


تمثل مجموعة من الأنماط التي تشترك في تصميم أساسي مشابه. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام operator new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class FontFamily : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Clone](./clone/)() | يعيد نسخة من كائن [FontFamily](./) الحالي. |
| [Dispose](./dispose/)() | يطلق جميع موارد نظام التشغيل التي حصل عليها الكائن الحالي. |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | يحدد ما إذا كان الكائنان الحالي والمحدد متطابقين. |
| [FontFamily](./fontfamily/)(const String\&) | ينشئ نسخة جديدة من فئة [FontFamily](./) التي تمثل عائلة خطوط بالاسم المحدد. |
| [FontFamily](./fontfamily/)(const String\&, const SharedPtr\<Text::FontCollection\>\&) | ينشئ نسخة جديدة من [FontFamily](./) في مجموعة الخطوط المحددة بالاسم المحدد. |
| [FontFamily](./fontfamily/)(Text::GenericFontFamilies) | ينشئ نسخة جديدة من [FontFamily](./) من عائلة الخطوط العامة المحددة. |
| static [get_Families](./get_families/)() | يعيد مصفوفة تحتوي على جميع كائنات [FontFamily](./) المرتبطة بسياق الرسومات الحالي. |
| static [get_GenericMonospace](./get_genericmonospace/)() | يعيد كائن [FontFamily](./) يمثل عائلة خطوط أحادية العرض عامة. |
| static [get_GenericSansSerif](./get_genericsansserif/)() | يعيد كائن [FontFamily](./) يمثل عائلة خطوط سانس سيريف عامة. |
| static [get_GenericSerif](./get_genericserif/)() | يعيد كائن [FontFamily](./) يمثل عائلة خطوط سيريف عامة. |
| [get_Name](./get_name/)() const | يعيد اسم عائلة الخط التي يمثلها الكائن الحالي. |
| [GetCellAscent](./getcellascent/)(FontStyle) | يعيد ارتفاع الخلية العلوية لعائلة الخط التي يمثلها الكائن الحالي للنمط الخط المحدد. |
| [GetCellDescent](./getcelldescent/)(FontStyle) | يعيد انخفاض الخلية لعائلة الخط التي يمثلها الكائن الحالي للنمط الخط المحدد. |
| [GetEmHeight](./getemheight/)(FontStyle) | يعيد ارتفاع مربع الإيم بوحدات تصميم الخط للنمط المحدد. |
| [GetLineSpacing](./getlinespacing/)(FontStyle) | يعيد تباعد السطر لعائلة الخط التي يمثلها الكائن الحالي للنمط الخط المحدد. |
| [GetName](./getname/)(int) const | يعيد اسم عائلة الخط التي يمثلها الكائن الحالي. |
| [IsStyleAvailable](./isstyleavailable/)(FontStyle) | يحدد ما إذا كان نمط الخط المحدد متاحًا. |
| virtual [~FontFamily](./~fontfamily/)() | المدمر. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
