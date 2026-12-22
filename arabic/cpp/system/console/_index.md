---
title: "System::Console فئة"
linktitle: "Console"
second_title: "Aspose.Font لـ C++"
description: "System::Console فئة. توفر طرقًا لإخراج البيانات إلى تدفق الإخراج القياسي. هذا نوع ثابت لا يحتوي على خدمات مثيل. يجب ألا تقوم بإنشاء مثيلات منه بأي وسيلة في C++."
type: docs
weight: 1600
url: /ar/cpp/system/console/
---
## Console class


يوفر طرقًا لإخراج البيانات إلى تدفق الإخراج القياسي. هذا نوع ثابت لا يقدم خدمات مثيلات. يجب ألا تنشئ مثيلات له بأي وسيلة.

```cpp
class Console
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [Beep](./beep/)() | غير مُنفّذ. |
| static [get_Error](./get_error/)() | يعيد مؤشرًا مشتركًا يشير إلى الكائن الذي يمثل تدفق الخطأ القياسي. |
| static [get_In](./get_in/)() | يعيد مؤشرًا مشتركًا يشير إلى الكائن الذي يمثل تدفق الإدخال القياسي. |
| static [get_Out](./get_out/)() | يعيد مؤشرًا مشتركًا يشير إلى الكائن الذي يمثل تدفق الإخراج القياسي. |
| static [Mute](./mute/)(bool) | يكتم أو يلغي كتم تدفق الإخراج القياسي. |
| static [ReadKey](./readkey/)() | غير مُنفّذ. |
| static [set_Title](./set_title/)(const String\&) | يضبط عنوان نافذة وحدة التحكم. |
| static [SetError](./seterror/)(const SharedPtr\<System::IO::TextWriter\>\&) | يعين الكائن المحدد إلى خاصية Error الخاصة بالفئة. |
| static [SetIn](./setin/)(const SharedPtr\<System::IO::TextReader\>\&) | يضبط خاصية In إلى كائن TextReader المحدد. |
| static [SetOut](./setout/)(const SharedPtr\<System::IO::TextWriter\>\&) | يعين الكائن المحدد إلى خاصية Out الخاصة بالفئة. |
| static [Write](./write/)(const SharedPtr\<T\>\&) | يُخرج تمثيل النص للكائن المحدد إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(bool) | يُخرج تمثيل النص لقيمة bool إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(char_t) | يُخرج قيمة الحرف المحددة إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&) | يُخرج تمثيل النص لمصفوفة الأحرف المحددة إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const Decimal\&) | يُخرج تمثيل النص للقيمة [Decimal](../decimal/) إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(double) | يُخرج تمثيل النص لقيمة عدد عائم بدقة مزدوجة إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(float) | يُخرج تمثيل النص لقيمة عدد عائم بدقة مفردة إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(int32_t) | يُخرج تمثيل النص لقيمة عدد صحيح 32-بت إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(int64_t) | يُخرج تمثيل النص لقيمة عدد صحيح 64-بت إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const String\&) | يُخرج كائن السلسلة المحدد إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const char_t *) | يُخرج c-string المحدد إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const TypeInfo\&) | يُخرج تمثيل النص للقيمة [TypeInfo](../typeinfo/) إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(uint32_t) | يُخرج تمثيل النص لقيمة عدد صحيح غير موقع 32-بت إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(uint64_t) | يُخرج تمثيل السلسلة للقيمة الصحيحة غير الموقعة ذات 64 بت إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const ArrayPtr\<char_t\>\&, int32_t, int32_t) | يُخرج تمثيل السلسلة للنطاق المحدد من مصفوفة الأحرف المحددة إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const String\&, Args\&&...) | يُخرج تمثيل السلسلة للمعاملات المحددة المُنسقة وفقًا للتنسيق المحدد إلى تدفق الإخراج القياسي. |
| static [Write](./write/)(const char *) |  |
| static [WriteLine](./writeline/)() | يُخرج فاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const SharedPtr\<T\>\&) | يُخرج تمثيل السلسلة للكائن المحدد متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(bool) | يُخرج تمثيل السلسلة للقيمة المنطقية (bool) متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(char_t) | يُخرج قيمة الحرف المحددة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&) | يُخرج تمثيل السلسلة لمصفوفة الأحرف المحددة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const Decimal\&) | يُخرج تمثيل السلسلة لقيمة [Decimal](../decimal/) متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(double) | يُخرج تمثيل السلسلة لقيمة عدد عائم مزدوج الدقة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(float) | يُخرج تمثيل السلسلة لقيمة عدد عائم أحادي الدقة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(int32_t) | يُخرج تمثيل السلسلة لقيمة عدد صحيح 32 بت متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(int64_t) | يُخرج تمثيل السلسلة لقيمة عدد صحيح 64 بت متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const String\&) | يُخرج كائن السلسلة المحدد متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const char_t *) | يُخرج السلسلة C المحددة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const TypeInfo\&) | يُخرج تمثيل السلسلة لقيمة [TypeInfo](../typeinfo/) متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(uint32_t) | يُخرج تمثيل السلسلة للقيمة الصحيحة غير الموقعة ذات 32 بت متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(uint64_t) | يُخرج تمثيل السلسلة للقيمة الصحيحة غير الموقعة ذات 64 بت متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const ArrayPtr\<char_t\>\&, int, int) | يُخرج تمثيل السلسلة للنطاق المحدد من مصفوفة الأحرف المحددة متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const Exception\&) | يُخرج تمثيل السلسلة للكائن [Exception](../exception/) المحدد متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const String\&, Args\&&...) | يُخرج تمثيل السلسلة للمعاملات المحددة المُنسقة وفقًا للتنسيق المحدد متبوعًا بفاصل السطر الحالي إلى تدفق الإخراج القياسي. |
| static [WriteLine](./writeline/)(const char *) |  |
## ملاحظات



```cpp
#include "system/console.h"
#include <array>

int main()
{
  using namespace System;

  // اطبع رسالة الترحيب.
  Console::WriteLine(u"Hello, world!");

  // أنشئ مثيلًا من الفئة 'std::array'.
  std::array<int, 5> arr = {1, 2, 3, 4, 5};

  // اطبع عناصر المصفوفة.
  for (auto el: arr)
  {
    Console::Write(u"{0} ", el);
  }
  Console::WriteLine();

  return 0;
}
/*
This code example produces the following output:
Hello, world!
1 2 3 4 5
*/
```

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
