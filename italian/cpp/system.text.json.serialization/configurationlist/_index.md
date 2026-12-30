---
title: "classe System::Text::Json::Serialization::ConfigurationList"
linktitle: "ConfigurationList"
second_title: "Aspose.Font per C++"
description: "Come utilizzare la classe System::Text::Json::Serialization::ConfigurationList in C++."
type: docs
weight: 100
url: /it/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Restituisce l'iteratore che punta al primo elemento (se presente) della collezione. |
| [begin](./begin/)() const | Restituisce l'iteratore che punta al primo elemento (se presente) dell'istanza della collezione qualificata come const. |
| [cbegin](./cbegin/)() const | Restituisce l'iteratore che punta al primo elemento qualificato come const (se presente) della collezione. |
| [cend](./cend/)() const | Restituisce l'iteratore che punta subito dopo l'ultimo elemento qualificato come const (se presente) della collezione. |
| [Clear](./clear/)() override | Elimina tutti gli elementi dalla collezione. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Restituisce un iteratore che punta subito dopo l'ultimo elemento (se presente) della collezione. |
| [end](./end/)() const | Restituisce un iteratore che punta subito dopo l'ultimo elemento (se presente) dell'istanza const-qualified della collezione. |
| [get_Count](./get_count/)() const override | Ottiene il numero di elementi nella collezione. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Verifica se la collezione è di sola lettura. |
| [GetEnumerator](./getenumerator/)() override | Ottiene l'enumeratore. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Restituisce l'indice della prima occorrenza dell'elemento nel contenitore. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Imposta il n‑esimo argomento del modello come puntatore debole (anziché condiviso). Consente di passare i puntatori nei contenitori alla modalità debole. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Restituisce un iteratore che punta al primo elemento (se presente) dell'istanza const-qualified della collezione. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Restituisce l'iteratore che punta al primo elemento (se presente) della collezione. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Restituisce un iteratore che punta subito dopo l'ultimo elemento (se presente) dell'istanza const-qualified della collezione. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Restituisce un iteratore che punta subito dopo l'ultimo elemento (se presente) della collezione. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [const_iterator](./const_iterator/) | Tipo di iteratore const. |
| [iterator](./iterator/) | Tipo di iteratore. |
| [iterator_holder_type](./iterator_holder_type/) | Un tipo di collezione il cui tipo di iteratore è usato come tipo di iteratore nella collezione corrente. |
| [virtualized_iterator](./virtualized_iterator/) | Tipo virtualizzato. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Tipo di elemento virtualizzato. |
## Vedi anche

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
