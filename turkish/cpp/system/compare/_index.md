---
title: "System::Compare yöntemi"
linktitle: "Karşılaştır"
second_title: "Aspose.Font C++ için"
description: "System::Compare yöntemi. C++'da iki kayan nokta değerini karşılaştırır."
type: docs
weight: 17300
url: /tr/cpp/system/compare/
---
## System::Compare(const TA\&, const TB\&) method


İki kayan nokta değerini karşılaştırır.

```cpp
template<typename TA,typename TB> std::enable_if_t<std::is_floating_point<TA>::value &&std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| Parametre | Açıklama |
| --- | --- |
| TA | İlk karşılaştırılanın tipi |
| TB | İkinci karşılaştırılanın tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| a | const TA\& | İlk karşılaştırılan |
| b | const TB\& | İkinci karşılaştırılan |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Compare(const TA\&, const TB\&) method


İki değeri karşılaştırır.

```cpp
template<typename TA,typename TB> std::enable_if_t<!std::is_floating_point<TA>::value &&!std::is_floating_point<TB>::value, int> System::Compare(const TA &a, const TB &b)
```


| Parametre | Açıklama |
| --- | --- |
| TA | İlk karşılaştırılanın tipi |
| TB | İkinci karşılaştırılanın tipi |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| a | const TA\& | İlk karşılaştırılan |
| b | const TB\& | İkinci karşılaştırılan |

### ReturnValue

-1 if **a** compares less than **b**; 0 if the values are equal; 1 if **a** compares greater than **b**

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
