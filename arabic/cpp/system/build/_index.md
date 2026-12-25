---
title: "System::Build method"
linktitle: "Build"
second_title: "Aspose.Font لـ C++"
description: "System::Build method. بناء كائن بملكية مباشرة في C++."
type: docs
weight: 16400
url: /ar/cpp/system/build/
---
## System::Build method


بناء كائن بملكية مباشرة.

```cpp
template<typename T,typename...> Details::ObjectBuilder<T> System::Build(Args &&... args)
```


| معامل | الوصف |
| --- | --- |
| T | نوع الكائن الذي سيتم بناؤه |
| Args | أنواع الوسائط لإنشاء الكائن |

| معامل | نوع | الوصف |
| --- | --- | --- |
| args | Args\&&... | الوسائط لتمريرها إلى مُنشئ الكائن |

### ReturnValue

ObjectBuilder مُكوّن لإنشاء كائن مباشر
## ملاحظات



[Object](../object/) construction must be finished with [Get()](../get/) call 

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
