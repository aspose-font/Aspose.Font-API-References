---
title: "System::SmartPtr::operator[] yöntemi"
linktitle: "operator[]"
second_title: "Aspose.Font C++ için"
description: "System::SmartPtr::operator[] yöntemi. Dizi elemanları için erişimci. Yalnızca SmartPtr_ C++'ta System::Array'nin özelleştirmesi ise derlenir."
type: docs
weight: 3000
url: /tr/cpp/system/smartptr/operator[]/
---
## SmartPtr::operator[] method


Dizi elemanları için erişimci. Yalnızca [SmartPtr_](../smartptr_/) [System::Array](../../array/) özelleştirmesi ise derlenir.

```cpp
template<typename IdxType> decltype(System::Details::GetByIndex(std::declval<const SmartPtr_ *>(), std::declval<IdxType>())) System::SmartPtr<T>::operator[](IdxType idx) const
```


| Parametre | Açıklama |
| --- | --- |
| IdxType | Dizin tipi (tam sayı varsayılır). |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| idx | IdxType | [Index](../../index/) dizide. |

### ReturnValue

[Array](../../array/) value at idx position.

## Ayrıca Bakınız

* Typedef [SmartPtr_](../smartptr_/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
