---
title: "طريقة System::Buffers::ArrayPool::Return"
linktitle: "إرجاع"
second_title: "Aspose.Font لـ C++"
description: "طريقة System::Buffers::ArrayPool::Return. تُعيد المخزن المؤقت المستأجر مسبقًا إلى المجموعة في C++."
type: docs
weight: 300
url: /ar/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


يعيد مخزنًا مستأجرًا مسبقًا إلى المجموعة.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| معامل | نوع | الوصف |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | المخزن المؤقت الذي تم الحصول عليه مسبقًا من [Rent()](../rent/). |
| clearArray | bool | إذا كان true، يتم مسح محتويات المخزن المؤقت قبل التجميع. |
## ملاحظات



المصفوفات التي لا يتطابق طولها مع إعدادات هذه المجموعة (مثل تلك التي تم تخصيصها بواسطة [Rent()](../rent/) بما يتجاوز m_maxArrayLength، أو التي تأتي من مجموعة أخرى) لا تُجمع وتُفرج عنها ببساطة عبر آلية عدّ الإشارات / [GC](../../../system/gc/).

## انظر أيضًا

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
