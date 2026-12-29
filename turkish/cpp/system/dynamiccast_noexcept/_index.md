---
title: "System::DynamicCast_noexcept yöntemi"
linktitle: "DinamikDönüştür_noexcept"
second_title: "Aspose.Font C++ için"
description: "System::DynamicCast_noexcept yöntemi. Eski, kullanımdan kalkmış dönüşümler. Gelecek C++ sürümlerinde kaldırılacak."
type: docs
weight: 19200
url: /tr/cpp/system/dynamiccast_noexcept/
---
## System::DynamicCast_noexcept(const TFrom\&) method


Eski, kullanımdan kalkmış dönüşümler. Gelecek sürümlerde kaldırılacak.

```cpp
template<typename TTo,typename TFrom> std::enable_if<IsExceptionWrapper<TFrom>::value &&IsExceptionWrapper<TTo>::value &&(std::is_convertible<TTo, TFrom>::value||std::is_base_of<TTo, TFrom>::value), TTo>::type System::DynamicCast_noexcept(const TFrom &obj) noexcept
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef [Exception](../exception/) türü. |
| TFrom | Kaynak [Exception](../exception/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | const TFrom\& | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu, aksi takdirde nullptr döndürür.
## Açıklamalar


Dinamik dönüşümü [Exception](../exception/) nesneleri üzerinde gerçekleştirir. ## Kullanımdan Kaldırıldı
Geriye dönük uyumluluk için bırakılmıştır. Bunun yerine AsCast kullanın.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DynamicCast_noexcept(SmartPtr\<TFrom\> const\&) method


[SmartPtr](../smartptr/) nesneleri üzerinde dinamik dönüşüm gerçekleştirir.

```cpp
template<typename TTo,typename TFrom> std::enable_if<!IsExceptionWrapper<TTo>::value, typenameCastResult<TTo>::type>::type System::DynamicCast_noexcept(SmartPtr<TFrom> const &obj) noexcept
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef işaret edilen tür. |
| TFrom | Kaynak işaret edilen tür. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> const\& | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu, aksi takdirde nullptr döndürür.

## Deprecated
Geriye dönük uyumluluk için bırakılmıştır. Bunun yerine AsCast kullanın.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::DynamicCast_noexcept(SmartPtr\<TFrom\>) method


Nesneler üzerinde dinamik dönüşüm yaparak [Exception](../exception/) nesnelerine dönüştürür.

```cpp
template<typename TTo,typename TFrom> std::enable_if<std::is_same<System::Object, TFrom>::value &&IsExceptionWrapper<TTo>::value, TTo>::type System::DynamicCast_noexcept(SmartPtr<TFrom> obj) noexcept
```


| Parametre | Açıklama |
| --- | --- |
| TTo | Hedef [Exception](../exception/) türü. |
| TFrom | [Object](../object/) türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | SmartPtr\<TFrom\> | Kaynak gösterici. |

### ReturnValue

Dönüşüm izinliyse dönüşüm sonucunu, aksi takdirde nullptr döndürür.

## Deprecated
Geriye dönük uyumluluk için bırakılmıştır. Bunun yerine AsCast kullanın.

## Ayrıca Bakınız

* Class [Object](../object/)
* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
