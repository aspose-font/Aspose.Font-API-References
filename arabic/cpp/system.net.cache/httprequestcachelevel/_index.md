---
title: "System::Net::Cache::HttpRequestCacheLevel عدد"
linktitle: "HttpRequestCacheLevel"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Cache::HttpRequestCacheLevel عدد. يصف هذا العدد إعدادات التخزين المؤقت لـ HTTP في C++."
type: docs
weight: 400
url: /ar/cpp/system.net.cache/httprequestcachelevel/
---
## HttpRequestCacheLevel enum


يصف التعداد إعدادات التخزين المؤقت لـ HTTP.

```cpp
enum class HttpRequestCacheLevel
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| افتراضي | 0 | يُلبي طلبًا لمورد إما باستخدام النسخة المخزنة مؤقتًا من المورد أو بإرسال طلب للمورد إلى الخادم. |
| BypassCache | 1 | يلبي طلبًا باستخدام الخادم. |
| CacheOnly | 2 | يستخدم دائمًا ذاكرة التخزين المؤقت للعميل للحصول على مورد. |
| CacheIfAvailable | 3 | يُلبي طلبًا لمورد من الذاكرة المؤقتة إذا كان المورد متاحًا، وإلا يرسل طلبًا إلى الخادم. |
| Revalidate | 4 | استخدام نسخة محلية من المورد إذا كان طابع الوقت للعميل هو نفسه طابع الوقت للمورد على الخادم. وإلا، يتم تنزيل المورد من الخادم. |
| Reload | 5 | يتم دائمًا تنزيل المورد من الخادم. |
| NoCacheNoStore | 6 | لا يلبي الطلب أبدًا باستخدام الموارد من الذاكرة المؤقتة ولا يقوم بتخزين الموارد. |
| CacheOrNextCacheOnly | 7 | يلبي طلبًا لمورد إما من ذاكرة التخزين المؤقت للكمبيوتر المحلي أو من ذاكرة تخزين مؤقتة بعيدة على الشبكة المحلية. |
| تحديث | 8 | يلبي الطلب باستخدام الخادم أو ذاكرة تخزين مؤقت غير الذاكرة المؤقتة المحلية. |

## انظر أيضًا

* Namespace [System::Net::Cache](../)
* Library [Aspose.Font for C++](../../)
