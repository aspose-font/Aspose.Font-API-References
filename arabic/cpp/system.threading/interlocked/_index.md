---
title: "فئة System::Threading::Interlocked class"
linktitle: "Interlocked"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Threading::Interlocked. توفر API للعمليات الآمنة عبر الخيوط. هذه فئة ثابتة لا تحتوي على خدمات مثيل. يجب ألا تقوم بإنشاء مثيلات منها بأي وسيلة في C++."
type: docs
weight: 800
url: /ar/cpp/system.threading/interlocked/
---
## Interlocked class


يوفر API للعمليات الآمنة عبر الخيوط. هذا نوع ثابت لا يقدم خدمات مثيل. لا يجب عليك أبداً إنشاء مثيلات له بأي وسيلة.

```cpp
class Interlocked
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [Add](./add/)(int32_t\&, int32_t) | يزيد القيمة بشكل ذري. |
| static [Add](./add/)(int64_t\&, int64_t) | يزيد القيمة بشكل ذري. |
| static [CompareExchange](./compareexchange/)(T\&, T, T) | يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة. |
| static [CompareExchange](./compareexchange/)(T\&, T, T) | يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة. غير مطبق. |
| static [CompareExchange](./compareexchange/)(int32_t\&, int32_t, int32_t, bool\&) | يقارن ويبدل القيمة على المتغير: يتحقق مما إذا كان المتغير يساوي قيمة محددة ويخزن القيمة الجديدة فقط إذا كانت القيمة المخزنة تطابق المتوقعة. |
| static [Decrement](./decrement/)(int32_t\&) | ينقص القيمة بشكل ذري. |
| static [Decrement](./decrement/)(int64_t\&) | ينقص القيمة بشكل ذري. |
| static [Exchange](./exchange/)(T\&, T) | يبدل القيمة على المتغير: يخزن القيمة الجديدة ويعيد القيمة التي كان المتغير يحملها مباشرةً قبل التخزين. |
| static [Exchange](./exchange/)(T\&, T) | يبدل القيمة على المتغير: يخزن القيمة الجديدة ويعيد القيمة التي كان المتغير يحملها مباشرةً قبل التخزين. غير مطبق. |
| static [ExchangeAdd](./exchangeadd/)(int32_t\&, int32_t) | يزيد القيمة بشكل ذري عبر إجراء exchange-add. |
| static [ExchangeAdd](./exchangeadd/)(int64_t\&, int64_t) | يزيد القيمة بشكل ذري عبر إجراء exchange-add. |
| static [Increment](./increment/)(int32_t\&) | يزيد القيمة بشكل ذري. |
| static [Increment](./increment/)(int64_t\&) | يزيد القيمة بشكل ذري. |
| static [Read](./read/)(int64_t\&) | يعيد قيمة 64-بت، تم تحميلها كعملية ذرية. |
## انظر أيضًا

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
