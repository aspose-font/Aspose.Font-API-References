---
title: "فئة System::Drawing::TextureBrush"
linktitle: "TextureBrush"
second_title: "Aspose.Font لـ C++"
description: "System::Drawing::TextureBrush فئة. تمثل فرشاة تستخدم صورة لملء داخل الشكل. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة System::MakeObject(). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام operator new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2800
url: /ar/cpp/system.drawing/texturebrush/
---
## TextureBrush class


تمثل فرشاة تستخدم صورة لملء داخل الشكل. يجب تخصيص كائنات هذه الفئة فقط باستخدام دالة [System::MakeObject()](../../system/makeobject/). لا تقم أبداً بإنشاء نسخة من هذا النوع على المكدس أو باستخدام operator new، حيث سيؤدي ذلك إلى أخطاء وقت التشغيل و/أو أعطال تأكيدية. احرص دائماً على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class TextureBrush : public System::Drawing::Brush
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Clone](./clone/)() override | ينشئ نسخة من الكائن الحالي. |
| [get_Image](./get_image/)() | يعيد صورة يستخدمها كائن [TextureBrush](./) الحالي. |
| [get_Transform](./get_transform/)() | يعيد نسخة من كائن Matrix يحدد التحولات الهندسية للفرشاة الممثلة بواسطة الكائن الحالي. |
| [get_WrapMode](./get_wrapmode/)() | يعيد قيمة تحدد كيفية تجانب الفرشاة الممثلة بواسطة الكائن الحالي. |
| [MultiplyTransform](./multiplytransform/)(const SharedPtr\<Drawing2D::Matrix\>\&, Drawing2D::MatrixOrder) | يضرب مصفوفة التحويل الخاصة بالكائن الحالي بالمصفوفة المحددة. |
| [ResetTransform](./resettransform/)() | يعيد تعيين مصفوفة التحويل الخاصة بالكائن الحالي لتصبح مصفوفة هوية. |
| [RotateTransform](./rotatetransform/)(float, Drawing2D::MatrixOrder) | يدور التحول الهندسي المحلي بالزاوية المحددة وفق الترتيب المحدد. |
| [ScaleTransform](./scaletransform/)(float, float, Drawing2D::MatrixOrder) | يقوم بتكبير التحول الهندسي المحلي بالعوامل المحددة وفق الترتيب المحدد. |
| [set_Transform](./set_transform/)(const System::SharedPtr\<Drawing2D::Matrix\>\&) | يضبط كائن Matrix يحدد التحولات الهندسية للفرشاة الممثلة بواسطة الكائن الحالي. |
| [set_WrapMode](./set_wrapmode/)(Drawing2D::WrapMode) | يضبط قيمة تحدد كيفية تجانب الفرشاة الممثلة بواسطة الكائن الحالي. |
| [TextureBrush](./texturebrush/)(const SharedPtr\<Image\>\&, Drawing2D::WrapMode) | ينشئ نسخة جديدة من فئة [TextureBrush](./) التي تستخدم الصورة المحددة. |
| [TextureBrush](./texturebrush/)(const SharedPtr\<Image\>\&, RectangleF, const SharedPtr\<Imaging::ImageAttributes\>\&) | ينشئ نسخة جديدة من فئة [TextureBrush](./) التي تستخدم الصورة المحددة. |
| [TextureBrush](./texturebrush/)(const SharedPtr\<Image\>\&, Rectangle, const SharedPtr\<Imaging::ImageAttributes\>\&) | ينشئ نسخة جديدة من فئة [TextureBrush](./) التي تستخدم الصورة المحددة. |
| [TextureBrush](./texturebrush/)(const SharedPtr\<Image\>\&, Drawing2D::WrapMode, RectangleF) | ينشئ نسخة جديدة من فئة [TextureBrush](./) التي تستخدم الصورة المحددة. |
| [TextureBrush](./texturebrush/)(const SharedPtr\<Image\>\&, Drawing2D::WrapMode, Rectangle) | ينشئ نسخة جديدة من فئة [TextureBrush](./) التي تستخدم الصورة المحددة. |
| [TranslateTransform](./translatetransform/)(float, float, Drawing2D::MatrixOrder) | ينقل التحول الهندسي المحلي بالأبعاد المحددة وفق الترتيب المحدد. |
| virtual [~TextureBrush](./~texturebrush/)() | المدمر. |
## انظر أيضًا

* Class [Brush](../brush/)
* Namespace [System::Drawing](../)
* Library [Aspose.Font for C++](../../)
