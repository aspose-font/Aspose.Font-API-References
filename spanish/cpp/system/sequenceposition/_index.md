---
title: "Clase System::SequencePosition"
linktitle: "SequencePosition"
second_title: "Aspose.Font para C++"
description: "Clase System::SequencePosition. Representa la posición de un elemento en una secuencia. Envuelve una referencia a un objeto segmento (normalmente mantenido por un ReadOnlySequence) y un desplazamiento entero dentro de ese segmento. Este tipo debe ser asignado en la pila y pasado a funciones por valor o por referencia. Nunca utilice la clase System::SmartPtr para gestionar objetos de este tipo en C++."
type: docs
weight: 6300
url: /es/cpp/system/sequenceposition/
---
## SequencePosition class


Representa la posición de un elemento en una secuencia. Envuelve una referencia a un objeto segmento (normalmente mantenido por un ReadOnlySequence) y un desplazamiento entero dentro de ese segmento. Este tipo debe ser asignado en la pila y pasado a funciones por valor o por referencia. Nunca utilice la clase [System::SmartPtr](../smartptr/) para gestionar objetos de este tipo.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Determina si el [SequencePosition](./) actual y el especificado representan la misma posición. |
| [GetHashCode](./gethashcode/)() const | Devuelve un código hash para el [SequencePosition](./) actual. |
| [GetInteger](./getinteger/)() const | Obtiene el desplazamiento entero que acompaña al segmento referenciado. |
| [GetObject](./getobject/)() const | Obtiene la referencia al segmento al que apunta esta posición. |
| [SequencePosition](./sequenceposition/)() | Construye un [SequencePosition](./) predeterminado que no hace referencia a ningún segmento. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Construye un [SequencePosition](./) que identifica la referencia al segmento especificado. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Construye un [SequencePosition](./) que identifica la referencia al segmento especificado y un desplazamiento entero dentro de ese segmento. |
## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
