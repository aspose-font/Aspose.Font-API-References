---
title: "Clase System::Collections::Generic::IEnumerable"
linktitle: "IEnumerable"
second_title: "Aspose.Font para C++"
description: "Clase System::Collections::Generic::IEnumerable. Interfaz del objeto que proporciona un enumerador sobre los elementos contenidos en C++."
type: docs
weight: 2300
url: /es/cpp/system.collections.generic/ienumerable/
---
## IEnumerable class


Interfaz de objeto que proporciona un enumerador sobre los elementos contenidos.

```cpp
template<typename T>class IEnumerable : public virtual System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo de elemento. |
## Métodos

| Método | Descripción |
| --- | --- |
| [begin](./begin/)() | Obtiene un iterador que apunta al primer elemento (si lo hay) de la colección. Este iterador no puede usarse para cambiar un objeto referenciado porque [GetEnumerator()](./getenumerator/) devuelve una copia del objeto de tipo T. |
| [begin](./begin/)() const | Obtiene el iterador que apunta al primer elemento (si lo hay) de la instancia calificada como const de la colección. |
| [cbegin](./cbegin/)() const | Obtiene el iterador que apunta al primer elemento calificado como const (si lo hay) de la colección. |
| [cend](./cend/)() const | Obtiene el iterador que apunta justo después del último elemento calificado como const (si lo hay) de la colección. |
| [end](./end/)() | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la colección. Este iterador no puede usarse para cambiar un objeto referenciado porque [GetEnumerator()](./getenumerator/) devuelve una copia del objeto de tipo T. |
| [end](./end/)() const | Obtiene un iterador que apunta justo después del último elemento (si lo hay) de la instancia calificada como const de la colección. |
| virtual [GetEnumerator](./getenumerator/)() | Obtiene el enumerador. |
| [LINQ_Aggregate](./linq_aggregate/)(const Func\<T, T, T\>\&) | Aplica una función acumuladora sobre una secuencia. |
| [LINQ_All](./linq_all/)(std::function\<bool(T)>) | Determina si todos los elementos de una secuencia cumplen una condición. |
| [LINQ_Any](./linq_any/)() | Determina si una secuencia contiene algún elemento. |
| [LINQ_Any](./linq_any/)(std::function\<bool(T)>) | Determina si existe algún elemento en una secuencia o si cumple una condición. |
| [LINQ_Average](./linq_average/)() | Calcula el promedio de una secuencia de valores numéricos. |
| [LINQ_Average](./linq_average/)(const Func\<T, ResultType\>\&) | Calcula el promedio de una secuencia de valores que se obtienen invocando una función de transformación en cada elemento de la secuencia de entrada. |
| [LINQ_Average](./linq_average/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Cast](./linq_cast/)() | Convierte los elementos al tipo especificado. |
| [LINQ_Cast](./linq_cast/)() |  |
| [LINQ_Concat](./linq_concat/)(SharedPtr\<IEnumerable\<T\>\>) | Concatena dos secuencias. |
| [LINQ_Contains](./linq_contains/)(T) | Determina si una secuencia contiene un valor especificado. |
| [LINQ_Count](./linq_count/)() | Devuelve el número de elementos en la secuencia (calculado mediante conteo directo). |
| [LINQ_Count](./linq_count/)(const Func\<T, bool\>\&) | Devuelve el número de elementos en la secuencia que cumplen la condición especificada. |
| [LINQ_Distinct](./linq_distinct/)() | Devuelve los elementos distintos de una secuencia usando el comparador de igualdad predeterminado para comparar valores. |
| [LINQ_ElementAt](./linq_elementat/)(int) | Devuelve el elemento en un índice especificado de una secuencia. |
| [LINQ_ElementAtOrDefault](./linq_elementatordefault/)(int) | Devuelve el elemento en un índice especificado de una secuencia. |
| [LINQ_First](./linq_first/)() | Devuelve el primer elemento de una secuencia. |
| [LINQ_First](./linq_first/)(const Func\<T, bool\>\&) | Devuelve el primer elemento de una secuencia que cumple la condición especificada. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)() | Devuelve el primer elemento de una secuencia, o un valor predeterminado si la secuencia está vacía. |
| [LINQ_FirstOrDefault](./linq_firstordefault/)(std::function\<bool(T)>) | Devuelve el primer elemento de la secuencia que cumple una condición o un valor predeterminado si no se encuentra tal elemento. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>) | Agrupa los elementos de una secuencia. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<T, Key\>, System::Func\<T, Element\>) | Agrupa los elementos de una secuencia. |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>) |  |
| [LINQ_GroupBy](./linq_groupby/)(System::Func\<Source, Key\>, System::Func\<Source, Element\>) |  |
| [LINQ_Last](./linq_last/)() | Devuelve el último elemento de una secuencia. |
| [LINQ_LastOrDefault](./linq_lastordefault/)() | Devuelve el último elemento de una secuencia, o un valor predeterminado si la secuencia está vacía. |
| [LINQ_Max](./linq_max/)() | Devuelve el elemento máximo de la secuencia. |
| [LINQ_Max](./linq_max/)(const Func\<T, ResultType\>\&) | Invoca una función de transformación en cada elemento de una secuencia genérica y devuelve el valor máximo resultante. |
| [LINQ_Max](./linq_max/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Min](./linq_min/)() | Devuelve el elemento mínimo de la secuencia. |
| [LINQ_Min](./linq_min/)(const Func\<T, ResultType\>\&) | Invoca una función de transformación en cada elemento de una secuencia genérica y devuelve el valor mínimo resultante. |
| [LINQ_Min](./linq_min/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_OfType](./linq_oftype/)() | Filtra los elementos de la secuencia según el tipo especificado. |
| [LINQ_OfType](./linq_oftype/)() |  |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<T, Key\>\&) | Ordena los elementos de una secuencia en orden ascendente según los valores clave seleccionados por keySelector. |
| [LINQ_OrderBy](./linq_orderby/)(const Func\<Source, Key\>\&) |  |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<T, Key\>\&) | Ordena los elementos de una secuencia en orden descendente según los valores clave seleccionados por keySelector. |
| [LINQ_OrderByDescending](./linq_orderbydescending/)(const Func\<Source, Key\>\&) |  |
| [LINQ_Reverse](./linq_reverse/)() | Invierte el orden de los elementos en una secuencia. |
| [LINQ_Select](./linq_select/)(const Func\<T, ResultType\>\&) | Transforma los elementos de una secuencia. |
| [LINQ_Select](./linq_select/)(const Func\<T, int32_t, ResultType\>\&) | Transforma cada elemento de una secuencia en una nueva forma incorporando el índice del elemento. |
| [LINQ_Select](./linq_select/)(const Func\<Source, Result\>\&) |  |
| [LINQ_Select](./linq_select/)(const Func\<Source, int32_t, Result\>\&) |  |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<T, SharedPtr\<IEnumerable\<ResultType\>\>\>\&) | Proyecta cada elemento de una secuencia y combina las secuencias resultantes en una sola secuencia. |
| [LINQ_SelectMany](./linq_selectmany/)(const Func\<Source, SharedPtr\<IEnumerable\<Result\>\>\>\&) |  |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>, const SharedPtr\<IEqualityComparer\<T\>\>\&) | Compara dos secuencias. |
| [LINQ_SequenceEqual](./linq_sequenceequal/)(SharedPtr\<IEnumerable\<T\>\>) | Compara dos secuencias. |
| [LINQ_Single](./linq_single/)() | Devuelve el único elemento de la secuencia y lanza una excepción si hay cero o más de un elemento. |
| [LINQ_Single](./linq_single/)(const Func\<T, bool\>\&) | Devuelve el único elemento de la secuencia que cumple una condición y lanza una excepción si hay cero o más de un elemento que lo cumpla. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)() | Devuelve el único elemento de la secuencia o el valor predeterminado si hay cero o más de un elemento. |
| [LINQ_SingleOrDefault](./linq_singleordefault/)(const Func\<T, bool\>\&) | Devuelve el único elemento de la secuencia que cumple una condición o el valor predeterminado si hay cero o más de un elemento que lo cumpla. |
| [LINQ_Skip](./linq_skip/)(int32_t) | Omite un número especificado de elementos contiguos desde el inicio de una secuencia y devuelve el resto. |
| [LINQ_Sum](./linq_sum/)() | Calcula la suma de todos los elementos en la secuencia. |
| [LINQ_Sum](./linq_sum/)(const Func\<T, ResultType\>\&) | Calcula la suma de todos los elementos en la secuencia. |
| [LINQ_Sum](./linq_sum/)(const Func\<Source, ResultType\>\&) |  |
| [LINQ_Take](./linq_take/)(int32_t) | Devuelve un número especificado de elementos contiguos desde el inicio de una secuencia. |
| [LINQ_ToArray](./linq_toarray/)() | Crea una matriz a partir de una secuencia. |
| [LINQ_ToList](./linq_tolist/)() | Crea una [List<T>](../list/) a partir de una secuencia. |
| [LINQ_Where](./linq_where/)(std::function\<bool(T)>) | Filtra una secuencia según el predicado especificado. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<T, TSecond, TResult\>\&) | Aplica una función especificada a los elementos correspondientes de dos secuencias, produciendo una secuencia de resultados. |
| [LINQ_Zip](./linq_zip/)(SharedPtr\<IEnumerable\<TSecond\>\>, const Func\<TFirst, TSecond, TResult\>\&) |  |
| virtual [virtualizeBeginConstIterator](./virtualizebeginconstiterator/)() const | Obtiene la implementación del iterador const begin para el contenedor actual. |
| virtual [virtualizeBeginIterator](./virtualizebeginiterator/)() | Obtiene la implementación del iterador begin para el contenedor actual. |
| virtual [virtualizeEndConstIterator](./virtualizeendconstiterator/)() const | Obtiene la implementación del iterador const end para el contenedor actual. |
| virtual [virtualizeEndIterator](./virtualizeenditerator/)() | Obtiene la implementación del iterador end para el contenedor actual. |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [const_iterator](./const_iterator/) | Tipo de iterador const. |
| [IEnumeratorType](./ienumeratortype/) | Información RTTI. |
| [iterator](./iterator/) | Tipo de iterador. |
| [ValueType](./valuetype/) |  |
| [virtualized_iterator](./virtualized_iterator/) | Tipo base del iterador interno. |
| [virtualized_iterator_element](./virtualized_iterator_element/) | Tipo de elemento del iterador interno. |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
