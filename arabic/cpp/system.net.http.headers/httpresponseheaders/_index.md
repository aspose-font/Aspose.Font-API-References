---
title: "System::Net::Http::Headers::HttpResponseHeaders فئة"
linktitle: "HttpResponseHeaders"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Net::Http::Headers::HttpResponseHeaders. تمثِّل مجموعة رؤوس ''Response''. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة System::MakeObject(). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر System::SmartPtr واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل في C++."
type: docs
weight: 1100
url: /ar/cpp/system.net.http.headers/httpresponseheaders/
---
## HttpResponseHeaders class


تمثِّل مجموعة رؤوس 'Response'. يجب تخصيص كائنات هذه الفئة فقط باستخدام الدالة [System::MakeObject()](../../system/makeobject/). لا تقم أبدًا بإنشاء نسخة من هذا النوع على المكدس أو باستخدام المشغل new، حيث سيتسبب ذلك في أخطاء وقت التشغيل أو أخطاء تأكيد. احرص دائمًا على تغليف هذه الفئة في مؤشر [System::SmartPtr](../../system/smartptr/) واستخدام هذا المؤشر لتمريره إلى الدوال كمعامل.

```cpp
class HttpResponseHeaders : public System::Net::Http::Headers::HttpHeaders
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddHeaders](./addheaders/)(System::SharedPtr\<HttpHeaders\>) override | يقوم بدمج مثيل HttpHeaders-class المحدد مع المثيل الحالي. |
| static [AddKnownHeaders](./addknownheaders/)(System::SharedPtr\<Collections::Generic::HashSet\<String\>\>) | يضيف الرؤوس المعروفة إلى المجموعة المحددة. |
| [get_AcceptRanges](./get_acceptranges/)() | معلومات RTTI. |
| [get_Age](./get_age/)() | يحصل على قيمة رأس 'Age'. |
| [get_CacheControl](./get_cachecontrol/)() | يحصل على قيمة رأس 'Cache-Control'. |
| [get_Connection](./get_connection/)() | يعيد قيمة رأس 'Connection'. |
| [get_ConnectionClose](./get_connectionclose/)() | يحصل على قيمة تشير إلى ما إذا كانت قيمة رأس 'Connection' تحتوي على 'Close'. |
| [get_Date](./get_date/)() | يحصل على قيمة رأس 'Date'. |
| [get_ETag](./get_etag/)() | يحصل على قيمة عنوان 'ETag'. |
| [get_Location](./get_location/)() | يحصل على قيمة رأس 'Location'. |
| [get_Pragma](./get_pragma/)() | يرجع قيمة من رأس 'Pragma'. |
| [get_ProxyAuthenticate](./get_proxyauthenticate/)() | يعيد قيمة رأس 'Proxy-Authenticate'. |
| [get_RetryAfter](./get_retryafter/)() | يحصل على قيمة رأس 'Retry-After'. |
| [get_Server](./get_server/)() | إرجاع قيمة من رأس 'Server'. |
| [get_Trailer](./get_trailer/)() | يرجع قيمة من رأس 'Trailer'. |
| [get_TransferEncoding](./get_transferencoding/)() | يرجع قيمة من رأس 'Transfer-Encoding'. |
| [get_TransferEncodingChunked](./get_transferencodingchunked/)() | يحصل على قيمة تشير إلى ما إذا كان قيمة رأس 'Transfer-Encoding' تحتوي على 'Chunked'. |
| [get_Upgrade](./get_upgrade/)() | يرجع قيمة من رأس 'Upgrade'. |
| [get_Vary](./get_vary/)() | إرجاع قيمة من رأس 'Vary'. |
| [get_Via](./get_via/)() | يرجع قيمة من رأس 'Via'. |
| [get_Warning](./get_warning/)() | يرجع قيمة من رأس 'Warning'. |
| [get_WwwAuthenticate](./get_wwwauthenticate/)() | إرجاع قيمة من رأس 'WWW-Authenticate'. |
| [HttpResponseHeaders](./httpresponseheaders/)() | ينشئ نسخة جديدة. |
| [set_Age](./set_age/)(Nullable\<TimeSpan\>) | تعيين قيمة لرأس 'Age'. |
| [set_CacheControl](./set_cachecontrol/)(System::SharedPtr\<CacheControlHeaderValue\>) | يضبط قيمة رأس 'Cache-Control'. |
| [set_ConnectionClose](./set_connectionclose/)(Nullable\<bool\>) | يضبط قيمة تشير إلى ما إذا كان قيمة رأس 'Connection' يحتوي على 'Close'. |
| [set_Date](./set_date/)(Nullable\<DateTimeOffset\>) | يضبط قيمة رأس 'Date'. |
| [set_ETag](./set_etag/)(System::SharedPtr\<EntityTagHeaderValue\>) | تعيين قيمة لرأس 'ETag'. |
| [set_Location](./set_location/)(System::SharedPtr\<Uri\>) | تعيين قيمة لرأس 'Location'. |
| [set_RetryAfter](./set_retryafter/)(System::SharedPtr\<RetryConditionHeaderValue\>) | تعيين قيمة لرأس 'Retry-After'. |
| [set_TransferEncodingChunked](./set_transferencodingchunked/)(Nullable\<bool\>) | يضبط قيمة تشير إلى ما إذا كانت قيمة عنوان 'Transfer-Encoding' تحتوي على 'Chunked'. |
## انظر أيضًا

* Class [HttpHeaders](../httpheaders/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
