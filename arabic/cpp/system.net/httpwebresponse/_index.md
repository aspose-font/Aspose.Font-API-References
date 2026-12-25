---
title: "System::Net::HttpWebResponse class"
linktitle: "HttpWebResponse"
second_title: "Aspose.Font لـ C++"
description: "System::Net::HttpWebResponse class. يمثل استجابة الويب HTTP. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject() function. لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 2200
url: /ar/cpp/system.net/httpwebresponse/
---
## HttpWebResponse class


يمثل استجابة الويب HTTP. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/) . لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل و/أو أخطاء التأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدم هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class HttpWebResponse : public System::Net::WebResponse
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Close](./close/)() override | يغلق تدفق الاستجابة. |
| [get_CharacterSet](./get_characterset/)() | غير مُنفّذ. |
| [get_ContentLength](./get_contentlength/)() override | معلومات RTTI. |
| [get_ContentType](./get_contenttype/)() override | إرجاع نوع MIME للمورد. |
| virtual [get_Cookies](./get_cookies/)() | إرجاع ملفات تعريف الارتباط المرتبطة باستجابة الويب. |
| [get_Headers](./get_headers/)() override | إرجاع مجموعة الرؤوس المرتبطة بالاستجابة الحالية. |
| virtual [get_Method](./get_method/)() | إرجاع طريقة HTTP. |
| [get_ResponseUri](./get_responseuri/)() override | إرجاع URI للمورد. |
| virtual [get_StatusCode](./get_statuscode/)() | إرجاع رمز حالة HTTP المرتبط باستجابة الويب. |
| virtual [get_StatusDescription](./get_statusdescription/)() | إرجاع تمثيل النصي لرمز الحالة. |
| [get_SupportsHeaders](./get_supportsheaders/)() override | إرجاع قيمة تشير إلى ما إذا كانت الاستجابة الحالية تدعم الرؤوس. |
| [GetResponseHeader](./getresponseheader/)(String) | إرجاع القيمة المقابلة لاسم الرأس المحدد. |
| [GetResponseStream](./getresponsestream/)() override | إرجاع تدفق الاستجابة. |
| [HttpWebResponse](./httpwebresponse/)(System::SharedPtr\<Http::HttpResponseMessage\>, System::SharedPtr\<Uri\>, System::SharedPtr\<CookieContainer\>) | ينشئ نسخة جديدة. |
## انظر أيضًا

* Class [WebResponse](../webresponse/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
