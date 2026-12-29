---
title: "Clase System::Xml::Schema::XmlSchemaFacet"
linktitle: "XmlSchemaFacet"
second_title: "Aspose.Font para C++"
description: "Clase System::Xml::Schema::XmlSchemaFacet. Una clase base para todos los facetas que se utilizan cuando los tipos simples se derivan mediante restricción en C++."
type: docs
weight: 2900
url: /es/cpp/system.xml.schema/xmlschemafacet/
---
## XmlSchemaFacet class


Una clase base para todas las facetas que se utilizan cuando los tipos simples se derivan por restricción.

```cpp
class XmlSchemaFacet : public System::Xml::Schema::XmlSchemaAnnotated
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [get_IsFixed](./get_isfixed/)() | Devuelve información que indica que este faceta está fija. |
| [get_Value](./get_value/)() | Devuelve el atributo **value** de la faceta. |
| virtual [set_IsFixed](./set_isfixed/)(bool) | Establece información que indica que este faceta está fija. |
| [set_Value](./set_value/)(const String\&) | Establece el atributo **value** de la faceta. |
| [XmlSchemaFacet](./xmlschemafacet/)() | Inicializa una nueva instancia de la clase [XmlSchemaFacet](./). |
## Typedefs

| Definición de tipo | Descripción |
| --- | --- |
| [Ptr](./ptr/) | Un alias para un puntero compartido a una instancia de esta clase. |
## Observaciones



Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree instancias de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

## Ver también

* Class [XmlSchemaAnnotated](../xmlschemaannotated/)
* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
