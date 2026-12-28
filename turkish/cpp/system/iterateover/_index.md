---
title: "System::IterateOver yöntemi"
linktitle: "ÜzerindeDöngü"
second_title: "Aspose.Font C++ için"
description: "System::IterateOver yöntemi. Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalayarak range-based for döngüsüyle kullanılmasını sağlar. Bu aşırı yükleme, begin(), end() yöntemleri olmayan Enumerable için hedef tip argümanı ile (auto& value : IterateOver<SomeType>(enumerable)) C++'ta kullanılabilir."
type: docs
weight: 25000
url: /tr/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalayarak range-based for döngüsüyle kullanılmasını sağlar. Bu aşırı yükleme, begin(), end() yöntemleri olmayan Enumerable için hedef tip argümanı ile (auto& value : IterateOver<SomeType>(enumerable)) kullanılabilir.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| T | Hedef tip, iterator tarafından döndürülmelidir |
| Dizilebilir | Sarmalanmış nesnenin tipi |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalayarak range-based for döngüsüyle kullanılmasını sağlar. Bu aşırı yükleme, Enumerable için varsayılan hedef tip ile kullanılır.

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Dizilebilir | Sarmalanmış nesnenin tipi |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalayarak range-based for döngüsüyle kullanılmasını sağlar. Bu aşırı yükleme, begin(), end() yöntemleri olan Enumerable için farklı hedef tip ve iteratorün orijinal value_type'ı ile kullanılır.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Dizilebilir | Sarmalanmış nesnenin tipi |
| T | Iterator tarafından döndürülmesi gereken hedef tip |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalar, böylece range-based for loop ile kullanılabilir. Bu aşırı yükleme, begin(), end() yöntemlerine sahip Enumerable için, hedef türü yineleyicinin orijinal value_type'ı ile aynı olur.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Dizilebilir | Sarmalanmış nesnenin tipi |
| T | Iterator tarafından döndürülmesi gereken hedef tip |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalar, böylece range-based for loop ile kullanılabilir. Bu aşırı yükleme, begin(), end() yöntemlerine sahip Enumerable için, (auto& value : IterateOver(enumerable)) ifadesi için varsayılan hedef türü argümanını kullanır.

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Dizilebilir | Sarmalanmış nesnenin tipi |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalar, böylece range-based for loop ile kullanılabilir. Bu aşırı yükleme, begin(), end() yöntemlerine sahip olmayan Enumerable için, (auto& value : IterateOver(enumerable)) ifadesi için varsayılan hedef türü argümanını kullanır ve aşağıdaki C# koduna benzer: foreach (var value in enumerable).

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| Dizilebilir | Sarmalanmış nesnenin tipi |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Bu işlev özelliği, enumerable (veya iterable) nesneyi sarmalayarak range-based for döngüsüyle kullanılmasını sağlar. Bu aşırı yükleme, begin(), end() yöntemleri olmayan Enumerable için hedef tip argümanı ile (auto& value : IterateOver<SomeType>(enumerable)) kullanılabilir.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parametre | Açıklama |
| --- | --- |
| T | Hedef tip, iterator tarafından döndürülmelidir |
| Dizilebilir | Sarmalanmış nesnenin tipi |

## Ayrıca Bakınız

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
