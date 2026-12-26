---
title: "Espacio de nombres System::Runtime::Serialization"
linktitle: "System::Runtime::Serialization"
second_title: "Aspose.Font para C++"
description: "Cómo usar el espacio de nombres System::Runtime::Serialization en C++."
type: docs
weight: 6200
url: /es/cpp/system.runtime.serialization/
---



## Clases

| Clase | Descripción |
| --- | --- |
| [FormatterConverter](./formatterconverter/) | Representa una implementación base de la interfaz [System::Runtime::Serialization::IFormatterConverter](./iformatterconverter/). |
| [IFormatterConverter](./iformatterconverter/) | Proporciona la conexión entre una instancia de [System::Runtime::Serialization::SerializationInfo](./serializationinfo/) y la clase proporcionada por el formateador que mejor se adapta para analizar los datos dentro de [System::Runtime::Serialization::SerializationInfo](./serializationinfo/). |
| [ISerializable](./iserializable/) | Interfaz de objeto que puede ser serializado. Los objetos de esta clase solo deben ser asignados usando la función [System::MakeObject()](../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento. |
| [SerializationInfo](./serializationinfo/) | Contiene un conjunto de campos nombrados que representan un objeto serializado. No implementado. Los objetos de esta clase solo deben ser asignados usando la función [System::MakeObject()](../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento. |
| [StreamingContext](./streamingcontext/) | Clase ficticia para que las clases traducidas que usan StreamingContext compilen. No administre instancias de esta clase mediante [SmartPtr](../system/smartptr/), deben ser asignadas solo en la pila. |
