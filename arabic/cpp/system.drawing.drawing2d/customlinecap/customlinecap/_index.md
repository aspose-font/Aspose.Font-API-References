---
title: "System::Drawing::Drawing2D::CustomLineCap::CustomLineCap مُنشئ"
linktitle: "CustomLineCap"
second_title: "Aspose.Font لـ C++"
description: "System::Drawing::Drawing2D::CustomLineCap::CustomLineCap مُنشئ. يُنشئ نسخة جديدة من فئة CustomLineCap التي تمثل قبعة خط مخصصة يحددها المستخدم بالخصائص المحددة في C++."
type: docs
weight: 100
url: /ar/cpp/system.drawing.drawing2d/customlinecap/customlinecap/
---
## CustomLineCap::CustomLineCap constructor


يُنشئ نسخة جديدة من فئة [CustomLineCap](../) التي تمثل قبعة خط مخصصة يحددها المستخدم بالخصائص المحددة.

```cpp
System::Drawing::Drawing2D::CustomLineCap::CustomLineCap(const SharedPtr<GraphicsPath> &fillPath, const SharedPtr<GraphicsPath> &strokePath, LineCap baseCap=LineCap::Flat, float baseInset=0)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| fillPath | const SharedPtr\<GraphicsPath\>\& | يحدد تعبئة للقبعة المخصصة |
| strokePath | const SharedPtr\<GraphicsPath\>\& | يحدد مخططًا للغطاء المخصص |
| baseCap | LineCap | غطاء الخط الأساسي الذي يتم إنشاء الغطاء المخصص منه |
| baseInset | float | يحدد المسافة بين الخط والغطاء |

## انظر أيضًا

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GraphicsPath](../../graphicspath/)
* Enum [LineCap](../../linecap/)
* Class [CustomLineCap](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Font for C++](../../../)
