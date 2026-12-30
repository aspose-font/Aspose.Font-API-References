---
title: "Clase System::Data::DataRow"
linktitle: "DataRow"
second_title: "Aspose.Font para C++"
description: "Clase System::Data::DataRow. Fila en el conjunto de datos. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 500
url: /es/cpp/system.data/datarow/
---
## DataRow class


Fila en el conjunto de datos. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
class DataRow : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_Table](./get_table/)() | Obtiene la tabla a la que pertenece la fila. |
| [GetChildRows](./getchildrows/)(const System::SharedPtr\<System::Data::DataRelation\>\&) | Obtiene las filas que se consideran hijas mediante la relación especificada. |
| [idx_get](./idx_get/)(const int32_t) | Información RTTI. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Data](../)
* Library [Aspose.Font for C++](../../)
