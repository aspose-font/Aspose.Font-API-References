---
title: "System::SmartPtr::operator* method"
linktitle: "operator*"
second_title: "Aspose.Font C++ için"
description: "System::SmartPtr::operator* method. İşaret edilen nesneye referans alır. C++'da göstericinin null olmadığını doğrular."
type: docs
weight: 2500
url: /tr/cpp/system/smartptr/operator_/
---
## SmartPtr::operator* method


İşaret edilen nesneye referans alır. İşaretçinin null olmadığını doğrular.

```cpp
Pointee_ & System::SmartPtr<T>::operator*() const
```


### ReturnValue

İşaret edilen nesneye referans.

## Ayrıca Bakınız

* Typedef [Pointee_](../pointee_/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
title: System::SmartPtr::operator< method
linktitle: operator<
second_title: Aspose.Font for C++
description: 'System::SmartPtr::operator< method. C++'da SmartPtr sınıfı için daha az karşılaştırma semantiği sağlar.'
type: docs
weight: 2700
url: /cpp/system/smartptr/operator_/
---
## SmartPtr::operator<(SmartPtr\<Y\> const\&) const method


[SmartPtr](../) sınıfı için daha az karşılaştırma semantiği sağlar.

```cpp
template<class Y> bool System::SmartPtr<T>::operator<(SmartPtr<Y> const &x) const
```


| Parametre | Açıklama |
| --- | --- |
| Y | Mevcut göstericiyle karşılaştırılacak göstericinin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | SmartPtr\<Y\> const\& | Mevcut olanla karşılaştırmak için gösterici. |

### ReturnValue

Eğer [SmartPtr](../) tarafından referans verilen nesne x'ten 'küçük' ise doğru, aksi takdirde yanlış.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::operator<(Y *) const method


[SmartPtr](../) sınıfı için daha az karşılaştırma semantiği sağlar.

```cpp
template<class Y> bool System::SmartPtr<T>::operator<(Y *p) const
```


| Parametre | Açıklama |
| --- | --- |
| Y | Mevcut göstericiyle karşılaştırılacak göstericinin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| p | Y * | Mevcut olanla karşılaştırmak için gösterici. |

### ReturnValue

Eğer [SmartPtr](../) tarafından referans verilen nesne p'den 'küçük' ise doğru, aksi takdirde yanlış.

## Ayrıca Bakınız

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
