---
title: "System::Collections::Generic::KeyIterator sınıfı"
linktitle: "KeyIterator"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::KeyIterator sınıfı. C++'ta anahtar erişimi sağlayan sözlük yineleyicisi."
type: docs
weight: 3200
url: /tr/cpp/system.collections.generic/keyiterator/
---
## KeyIterator class


[Dictionary](../dictionary/) iterator that provides key access.

```cpp
template<typename Dict>class KeyIterator : public System::Details::NativeIteratorWrapperBase<Dict::map_t::key_type, Dict::map_t::const_iterator>,
                                           private System::Details::IteratorPointerUpdater<Dict::map_t::key_type, false>
```


| Parametre | Açıklama |
| --- | --- |
| Dict | [Dictionary](../dictionary/) sınıfı. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [CloneIterator](./cloneiterator/)() const override | Geçerli yineleyiciyi klonlar. |
| [DecrementIterator](./decrementiterator/)() override | İteratörü bir adım geri hareket ettirir. |
| [IncrementIterator](./incrementiterator/)() override | İteratörü bir adım ileri hareket ettirir. |
| [KeyIterator](./keyiterator/)(typename Dict::map_t::const_iterator\&&, typename Dict::map_t::const_iterator\&&) | Yapıcı. |
| [KeyIterator](./keyiterator/)(const typename Dict::map_t::const_iterator\&, const typename Dict::map_t::const_iterator\&) | Yapıcı. |
| [KeyIterator](./keyiterator/)(KeyIterator\&&) | Taşıma yapıcı. |
| [ShiftIteratorBy](./shiftiteratorby/)(std::ptrdiff_t) override | İteratörü belirtilen adım sayısı kadar hareket ettirir. |
| virtual [~KeyIterator](./~keyiterator/)() | Yıkıcı. |

## Ayrıca Bakınız

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
