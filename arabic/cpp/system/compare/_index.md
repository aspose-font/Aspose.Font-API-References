---
title: "System::Compare method"
linktitle: "قارن"
second_title: "Aspose.Font لـ C++"
description: "System::Compare method. يقارن قيمتين عائمتي النقطة في C++."
type: docs
weight: 17300
url: /ar/cpp/system/compare/
---
## System::Compare(const TA\&, const TB\&) method


يقارن قيمتين عائمتي النقطة.

```cpp
template<typename TA,typename TB> std::enable_if_t<std::is_floating_point<TA>::value &&std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| معامل | الوصف |
| --- | --- |
| TA | نوع المقارن الأول |
| TB | نوع المقارن الثاني |

| معامل | نوع | الوصف |
| --- | --- | --- |
| a | const TA\& | المقارن الأول |
| b | const TB\& | المقارن الثاني |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Compare(const TA\&, const TB\&) method


يقارن قيمتين.

```cpp
template<typename TA,typename TB> std::enable_if_t<!std::is_floating_point<TA>::value &&!std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| معامل | الوصف |
| --- | --- |
| TA | نوع المقارن الأول |
| TB | نوع المقارن الثاني |

| معامل | نوع | الوصف |
| --- | --- | --- |
| a | const TA\& | المقارن الأول |
| b | const TB\& | المقارن الثاني |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
