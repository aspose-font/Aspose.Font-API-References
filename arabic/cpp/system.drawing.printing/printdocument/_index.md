---
title: "فئة System::Drawing::Printing::PrintDocument"
linktitle: "PrintDocument"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Drawing::Printing::PrintDocument. تُرسل المخرجات إلى طابعة عند الطباعة من تطبيق Windows Forms. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 500
url: /ar/cpp/system.drawing.printing/printdocument/
---
## PrintDocument class


تُرسل المخرجات إلى طابعة عند الطباعة من تطبيق [Windows](../../system.windows/) Forms. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أعطال التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class PrintDocument : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_PrinterSettings](./get_printersettings/)() | غير مُنفّذ. |
| [Print](./print/)() | غير مُنفّذ. |
| [set_DocumentName](./set_documentname/)(const String\&) | غير مُنفّذ. |
| [set_PrintController](./set_printcontroller/)(const SharedPtr\<PrintController\>\&) | غير مُنفّذ. |
| [set_PrinterSettings](./set_printersettings/)(const SharedPtr\<PrinterSettings\>\&) | غير مُنفّذ. |
## الحقول

| حقل | الوصف |
| --- | --- |
| [PrintPage](./printpage/) | حدث يُطلق عندما تكون هناك حاجة إلى مخرجات الطباعة للصفحة الحالية. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Drawing::Printing](../)
* Library [Aspose.Font for C++](../../)
