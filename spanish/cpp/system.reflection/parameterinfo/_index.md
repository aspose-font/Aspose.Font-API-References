---
title: "System::Reflection::ParameterInfo clase"
linktitle: "ParameterInfo"
second_title: "Aspose.Font para C++"
description: "System::Reflection::ParameterInfo clase. Descubre los atributos de un parámetro y proporciona acceso a los metadatos del parámetro. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 1000
url: /es/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Descubre los atributos de un parámetro y proporciona acceso a los metadatos del parámetro. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
class ParameterInfo : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Obtiene el valor predeterminado del parámetro. |
| [get_IsIn](./get_isin/)() const | Obtiene un valor que indica si este es un parámetro de entrada. |
| [get_IsOptional](./get_isoptional/)() const | Obtiene un valor que indica si este parámetro es opcional. |
| [get_IsOut](./get_isout/)() const | Obtiene un valor que indica si este es un parámetro de salida. |
| [get_IsRetval](./get_isretval/)() const | Obtiene un valor que indica si este es un parámetro Retval. |
| [get_Name](./get_name/)() const | Obtiene el nombre del parámetro. |
| [get_ParameterType](./get_parametertype/)() const | Obtiene el tipo de este parámetro. |
| [get_Position](./get_position/)() const | Obtiene la posición basada en cero del parámetro en la lista formal de parámetros. |
| [ParameterInfo](./parameterinfo/)() | Inicializa una nueva instancia de la clase [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Inicializa una nueva instancia de la clase [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Establece el nombre del parámetro. |
| [SetOptional](./setoptional/)(bool) | Establece la marca opcional. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Establece el tipo del parámetro. |
| [SetPosition](./setposition/)(int) | Establece la posición del parámetro en la lista de parámetros. |
| [ToString](./tostring/)() const override | Devuelve una cadena que representa el [ParameterInfo](./) actual. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
