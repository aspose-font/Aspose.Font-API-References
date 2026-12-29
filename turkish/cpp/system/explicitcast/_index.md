---
title: "System::ExplicitCast yöntemi"
linktitle: "AçıkDönüştür"
second_title: "Aspose.Font C++ için"
description: "System::ExplicitCast yöntemi. Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. C++'ta diziler arasında dönüşüm için kullanılır."
type: docs
weight: 20100
url: /tr/cpp/system/explicitcast/
---
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. Diziler arasında dönüşüm için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Array, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. nullptr dönüşümü için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Null, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. Yaygın kutudan çıkarma (unboxing) için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Unboxing, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. Arabirimlerin kutudan çıkarılması (unboxing) için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceUnboxing, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. [System::String](../string/) kutulaması için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::StringBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanarak sonuç türüne dönüştürür. Yaygın kutulama (boxing) için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Boxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Değer tiplerinden arabirimleri elde etmek için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Değer tipinin akıllı işaretçi olarak referans edilmesi gerektiğinde (arayüz tipiyle kısıtlanmış generiklerde, ancak bu arayüzü uygulayan yapı ile özelleştirilmiş) değer tiplerini yığına kopyalamak için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::HeapifyBoxing, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Enum kutulaması için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::EnumBoxing, SmartPtr<BoxedValueBase>> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Class [BoxedValueBase](../boxedvaluebase/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Nullable nesnenin kutusundan çıkarılması için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableUnboxing, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Nullable'ı kutulamak için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableBoxing, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Nesnenin nullable'a kutusundan çıkarılması için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToNullable, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Kaynak ve sonuç her ikisi de akıllı işaretçi olduğunda (sonuç türünde açık [SmartPtr<...>](../smartptr/) ile) kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::PointerToPointer, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Kaynak ve sonuç her ikisi de akıllı işaretçi olduğunda (sonuç türünde açık [SmartPtr<...>](../smartptr/) olmadan) kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Pointer, typename CastResult<Result>::type> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Nesneyi istisna olarak dönüştürmek için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::ObjectToException, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. İstisna sarmalayıcıları için kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Exception, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Typedef [Exception](../exception/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Basit yapıcı benzeri dönüşüm gerektiğinde kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Static, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(const Source\&) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Kaynak ve sonuç türleri aynı olduğunda kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::None, Result> System::ExplicitCast(const Source &value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::ExplicitCast(Source) method


Kaynak türü, açık dönüşüm kullanılarak sonuç türüne dönüştürülür. Ham işaretçiyi akıllı işaretçiye dönüştürürken kullanılır.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::RawPointer, typename CastResult<std::remove_pointer_t<Result>>::type> System::ExplicitCast(Source value)
```


| Parametre | Açıklama |
| --- | --- |
| Kaynak | Kaynak türü. |
| Sonuç | Sonuç türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | Source | [Object](../object/) dönüştürmek için. |

### ReturnValue

Dönüştürme sonucu.

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
