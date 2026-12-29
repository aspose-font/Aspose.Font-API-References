---
title: "فئة Aspose::Font::TransformationMatrix"
linktitle: "TransformationMatrix"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::TransformationMatrix. تمثل مصفوفة تحويل 3×3 | A B 0 | | C D 0 | | TX TY 1 | في C++."
type: docs
weight: 3000
url: /ar/cpp/aspose.font/transformationmatrix/
---
## TransformationMatrix class


تمثل مصفوفة تحويل 3×3 | A B 0 | | C D 0 | | TX TY 1 |.

```cpp
class TransformationMatrix : public System::ICloneable
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_A](./get_a/)() const | يحصل على قيمة مصفوفة التحويل A. |
| [get_B](./get_b/)() const | يحصل على قيمة مصفوفة التحويل B. |
| [get_C](./get_c/)() const | يحصل على قيمة مصفوفة التحويل C. |
| [get_D](./get_d/)() const | يحصل على قيمة مصفوفة التحويل D. |
| [get_TX](./get_tx/)() const | يحصل على قيمة مصفوفة التحويل TX. |
| [get_TY](./get_ty/)() const | يحصل على قيمة مصفوفة التحويل TY. |
| [idx_get](./idx_get/)(int32_t) | يوفر وصولًا إلى المصفوفة الأساسية. |
| [Multiply](./multiply/)(const System::SharedPtr\<TransformationMatrix\>\&) | يضرب مع مصفوفة تحويل أخرى. لا يغيّر مصفوفة التحويل الأصلية، ويعيد كائنًا جديدًا من نوع [TransformationMatrix](./). |
| [Scale](./scale/)(double, double, double\&, double\&) | يقوم بتكبير x و y باستخدام مصفوفة التحويل: x1 = A*x + C*y; y1 = B*x + D*y. |
| [set_A](./set_a/)(double) | يضبط قيمة مصفوفة التحويل A. |
| [set_B](./set_b/)(double) | يضبط قيمة مصفوفة التحويل B. |
| [set_C](./set_c/)(double) | يضبط قيمة مصفوفة التحويل C. |
| [set_D](./set_d/)(double) | يضبط قيمة مصفوفة التحويل D. |
| [set_TX](./set_tx/)(double) | يضبط قيمة مصفوفة التحويل TX. |
| [set_TY](./set_ty/)(double) | يضبط قيمة مصفوفة التحويل TY. |
| [ToArray](./toarray/)() | يخصص مصفوفة جديدة، ينسخ مصفوفة التحويل ويعيدها. |
| [Transform](./transform/)(double, double, double\&, double\&) | يحوِّل x و y باستخدام مصفوفة التحويل: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [TransformationMatrix](./transformationmatrix/)() | ينشئ مصفوفة تحويل قياسية 1 إلى 1: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](./transformationmatrix/)(const System::ArrayPtr\<double\>\&) | يقبل مصفوفة تحويل بالتمثيل الصفيفي التالي: [ A B C D TX TY ]. |
| [TransformationMatrix](./transformationmatrix/)(double, double, double, double, double, double) | ينشئ مصفوفة تحويل [ A B C D TX TY ]. |
| [UnScale](./unscale/)(double, double, double\&, double\&) | يعيد تحجيم x1 و y1 ويعيد x و y قبل مصفوفة التحويل. |
| [UnTransform](./untransform/)(double, double, double\&, double\&) | يعكس التحويل لـ x1 و y1 ويعيد x و y قبل مصفوفة التحويل. |
## ملاحظات


يحوِّل الإحداثيات بالطريقة التالية: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.
## انظر أيضًا

* Class [ICloneable](../../system/icloneable/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
