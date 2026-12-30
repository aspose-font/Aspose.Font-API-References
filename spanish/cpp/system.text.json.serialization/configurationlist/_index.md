---
title: "Clase System::Text::Json::Serialization::ConfigurationList"
linktitle: "ConfigurationList"
second_title: "Aspose.Font para C++"
description: "Cómo usar la clase System::Text::Json::Serialization::ConfigurationList en C++."
type: docs
weight: 100
url: /es/cpp/system.text.json.serialization/configurationlist/
---
## ConfigurationList class




```cpp
template<typename TItem>class ConfigurationList : public System::Collections::Generic::IList<TItem>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Add](./add/)(const TItem\&) override |  |
| [begin](./begin/)() | Obtiene el iterador que apunta al primer elemento (si lo hay) de la colección. |
| [begin](./begin/)() const | Obtiene el iterador que apunta al primer elemento (si lo hay) de la instancia calificada como const de la colección. |
| [cbegin](./cbegin/)() const | Obtiene el iterador que apunta al primer elemento calificado como const (si lo hay) de la colección. |
| [cend](./cend/)() const | Obtiene el iterador que apunta justo después del último elemento calificado como const (si lo hay) de la colección. |
| [Clear](./clear/)() override | Elimina todos los elementos de la colección. |
| [ConfigurationList](./configurationlist/)(System::SharedPtr\<Collections::Generic::IEnumerable\<TItem\>\>) |  |
| [Contains](./contains/)(const TItem\&) const override |  |
| [CopyTo](./copyto/)(System::SharedPtr\<Array\<TItem\>\>, int32_t) override |  |
| [end](./end/)() | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la colección. |
| [end](./end/)() const | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la instancia calificada como const de la colección. |
| [get_Count](./get_count/)() const override | Obtiene el número de elementos en la colección. |
| virtual [get_IsReadOnly](./get_isreadonly/)() const | Comprueba si la colección es de solo lectura. |
| [GetEnumerator](./getenumerator/)() override | Obtiene el enumerador. |
| [idx_get](./idx_get/)(int32_t) const override |  |
| [idx_set](./idx_set/)(int32_t, TItem) override |  |
| [IndexOf](./indexof/)(const TItem\&) const override | Obtiene el índice de la primera aparición del elemento en el contenedor. |
| [Insert](./insert/)(int32_t, const TItem\&) override |  |
| [Remove](./remove/)(const TItem\&) override |  |
| [RemoveAt](./removeat/)(int32_t) override |  |
| [SetTemplateWeakPtr](./settemplateweakptr/)(uint32_t) override | Establecer el n-ésimo argumento de plantilla como un puntero débil (en lugar de compartido). Permite cambiar los punteros en contenedores a modo débil. |
| [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const override | Obtiene un iterador que apunta al primer elemento (si lo hay) de la instancia calificada como const de la colección. |
| [virtualizeBeginIterator](./virtualizebeginiterator/)() override | Obtiene el iterador que apunta al primer elemento (si lo hay) de la colección. |
| [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const override | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la instancia calificada como const de la colección. |
| [virtualizeEndIterator](./virtualizeenditerator/)() override | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la colección. |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [const_iterator](./const_iterator/) | Tipo de iterador const. |
| [iterator](./iterator/) | Tipo de iterador. |
| [iterator_holder_type](./iterator_holder_type/) | Un tipo de colección cuyo tipo de iterador se usa como tipo de iterador en la colección actual. |
| [virtualized_iterator](./virtualized_iterator/) | Tipo virtualizado. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Tipo de elemento virtualizado. |
## Ver también

* Class [IList](../../system.collections.generic/ilist/)
* Namespace [System::Text::Json::Serialization](../)
* Library [Aspose.Font for C++](../../)
