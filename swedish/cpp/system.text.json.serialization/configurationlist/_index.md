---
title: "System::Text::Json::Serialization::ConfigurationList klass"
linktitle: "ConfigurationList"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Text::Json::Serialization::ConfigurationList klass i C++."
type: docs
weight: 100
url: /sv/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Hämtar iterator som pekar på det första elementet (om något) i samlingen. |
| [begin](./begin/)() const | Hämtar iterator som pekar på det första elementet (om något) i den const‑kvalificerade instansen av samlingen. |
| [cbegin](./cbegin/)() const | Hämtar iterator som pekar på det första const‑kvalificerade elementet (om något) i samlingen. |
| [cend](./cend/)() const | Hämtar iterator som pekar precis efter det sista const‑kvalificerade elementet (om något) i samlingen. |
| [Clear](./clear/)() override | Tar bort alla element från samlingen. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Hämtar iterator som pekar precis efter det sista elementet (om något) i samlingen. |
| [end](./end/)() const | Hämtar iterator som pekar precis efter det sista elementet (om något) i den const‑kvalificerade instansen av samlingen. |
| [get_Count](./get_count/)() const override | Hämtar antalet element i samlingen. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Kontrollerar om samlingen är skrivskyddad. |
| [GetEnumerator](./getenumerator/)() override | Hämtar enumerator. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Hämtar index för den första förekomsten av objektet i behållaren. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Sätt n:te mallargument till en svag pekare (istället för delad). Tillåter att byta pekare i behållare till svagt läge. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Hämtar iterator som pekar på det första elementet (om något) av den const‑kvalificerade instansen av samlingen. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Hämtar iterator som pekar på det första elementet (om något) i samlingen. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Hämtar iterator som pekar precis efter det sista elementet (om något) av den const‑kvalificerade instansen av samlingen. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Hämtar iterator som pekar precis efter det sista elementet (om något) i samlingen. |
## Typedefs

| Typedef | Beskrivning |
| --- | --- |
| [const_iterator](./const_iterator/) | Typ för const‑iterator. |
| [iterator](./iterator/) | Iterator‑typ. |
| [iterator_holder_type](./iterator_holder_type/) | En samlingstyp vars iterator‑typer används som iterator‑typer i den aktuella samlingen. |
| [virtualized_iterator](./virtualized_iterator/) | Virtualiserad typ. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Virtualiserad elementtyp. |
## Se även

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
