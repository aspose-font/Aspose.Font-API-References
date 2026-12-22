---
title: "System::Net::Cache::RequestCacheLevel enum"
linktitle: "RequestCacheLevel"
second_title: "Aspose.Font لـ C++"
description: "System::Net::Cache::RequestCacheLevel enum. يصف هذا التعداد إعدادات الذاكرة المؤقتة القابلة للتطبيق على أي WebRequest في C++."
type: docs
weight: 500
url: /ar/cpp/system.net.cache/requestcachelevel/
---
## RequestCacheLevel enum


يصف التعداد إعدادات الذاكرة المؤقتة القابلة للتطبيق على أي [WebRequest](../../system.net/webrequest/).

```cpp
enum class RequestCacheLevel
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| افتراضي | 0 | يُلبي طلبًا لمورد إما باستخدام النسخة المخزنة مؤقتًا من المورد أو بإرسال طلب للمورد إلى الخادم. |
| BypassCache | 1 | يُلبي طلبًا باستخدام الخادم. لا يتم أخذ أي مدخلات من الذاكرة المؤقتة. |
| CacheOnly | 2 | يُلبي طلبًا لمورد فقط من الذاكرة المؤقتة. سيتم رمي [WebException](../../system.net/webexception/) عندما لا يكون المورد موجودًا في ذاكرة التخزين المؤقت للعميل. |
| CacheIfAvailable | 3 | يُلبي طلبًا لمورد من الذاكرة المؤقتة إذا كان المورد متاحًا، وإلا يرسل طلبًا إلى الخادم. |
| Revalidate | 4 | استخدام نسخة محلية من المورد إذا كان طابع الوقت للعميل هو نفسه طابع الوقت للمورد على الخادم. وإلا، يتم تنزيل المورد من الخادم. |
| Reload | 5 | يتم دائمًا تنزيل المورد من الخادم. |
| NoCacheNoStore | 6 | لا يلبي الطلب أبدًا باستخدام الموارد من الذاكرة المؤقتة ولا يقوم بتخزين الموارد. |

## انظر أيضًا

* Namespace [System::Net::Cache](../)
* Library [Aspose.Font for C++](../../)
