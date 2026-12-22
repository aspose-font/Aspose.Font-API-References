---
title: "طريقة System::Equals< float, float >"
linktitle: "يساوي< float, float >"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Equals< float, float >. تخصيص للقيم ذات الفاصلة العائمة ذات الدقة المفردة. على الرغم من أن قيم NaN العائمة المزدوجة تُعرّف وفقًا لـ IEC 60559:1989 بأنها دائمًا لا تُقارن على أنها متساوية، فإن العقد الخاص بـ System.Object.Equals يتطلب أن تتوافق عمليات التجاوز مع متطلبات عامل التكافؤ. لذلك، تُعيد System.Double.Equals و System.Single.Equals القيمة True عند مقارنة قيمتين NaN، بينما تُعيد عامل المساواة القيمة False في تلك الحالة، كما هو مطلوب وفقًا للمعيار في C++."
type: docs
weight: 20000
url: /ar/cpp/system/equals_float,float_/
---
## System::Equals< float, float > method


تخصيص للقيم ذات الفاصلة العائمة ذات الدقة المفردة. على الرغم من أن قيم NaN العائمة المزدوجة تُعرّف وفقًا لـ IEC 60559:1989 بأنها دائمًا لا تُقارن على أنها متساوية، فإن العقد الخاص بـ [System.Object.Equals](../object/equals/) يتطلب أن تتوافق عمليات التجاوز مع متطلبات عامل التكافؤ. لذلك، تُعيد System.Double.Equals و System.Single.Equals القيمة True عند مقارنة قيمتين NaN، بينما تُعيد عامل المساواة القيمة False في تلك الحالة، كما هو مطلوب وفقًا للمعيار.

```cpp
bool System::Equals<float, float>(const float &a, const float &b)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| a | const float\& | المقارن الأول |
| b | const float\& | المقارن الثاني |

### ReturnValue

True إذا كانت القيمتان NaN أو متساويتين، وإلا - false

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
