---
title: "System::Text::Json::Serialization::ConfigurationList sınıfı"
linktitle: "ConfigurationList"
second_title: "Aspose.Font C++ için"
description: "C++'da System::Text::Json::Serialization::ConfigurationList sınıfını nasıl kullanılır?"
type: docs
weight: 100
url: /tr/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Koleksiyonun (varsa) ilk elemanına işaret eden yineleyiciyi alır. |
| [begin](./begin/)() const | Koleksiyonun const nitelikli örneğinin (varsa) ilk elemanına işaret eden yineleyiciyi alır. |
| [cbegin](./cbegin/)() const | Koleksiyonun (varsa) ilk const nitelikli elemanına işaret eden yineleyiciyi alır. |
| [cend](./cend/)() const | Koleksiyonun (varsa) son const nitelikli elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| [Clear](./clear/)() override | Koleksiyondan tüm elemanları siler. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Koleksiyonun (varsa) son elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| [end](./end/)() const | Koleksiyonun const nitelikli örneğinin (varsa) son elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| [get_Count](./get_count/)() const override | Koleksiyondaki eleman sayısını alır. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Koleksiyonun salt okunur olup olmadığını kontrol eder. |
| [GetEnumerator](./getenumerator/)() override | Enumeratörü alır. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Öğenin konteynerdeki ilk görünümünün indeksini alır. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | n'inci şablon argümanını zayıf gösterici (paylaşımlı yerine) olarak ayarlayın. Kapsayıcılardaki göstergeleri zayıf moda geçişe izin verir. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Koleksiyonun const nitelikli örneğinin (varsa) ilk elemanına işaret eden yineleyiciyi alır. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Koleksiyonun (varsa) ilk elemanına işaret eden yineleyiciyi alır. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Koleksiyonun const nitelikli örneğinin (varsa) son elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Koleksiyonun (varsa) son elemanının hemen sonrasına işaret eden yineleyiciyi alır. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [const_iterator](./const_iterator/) | Const yineleyici türü. |
| [iterator](./iterator/) | Yineleyici türü. |
| [iterator_holder_type](./iterator_holder_type/) | Geçerli koleksiyonda yineleyici türleri olarak kullanılan bir koleksiyon türü. |
| [virtualized_iterator](./virtualized_iterator/) | Sanallaştırılmış tür. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Sanallaştırılmış öğe türü. |
## Ayrıca Bakınız

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
