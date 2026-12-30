---
title: "Espacio de nombres System::Buffers"
linktitle: "System::Buffers"
second_title: "Aspose.Font para C++"
description: "Cómo usar el espacio de nombres System::Buffers en C++."
type: docs
weight: 2800
url: /es/cpp/system.buffers/
---



## Clases

| Clase | Descripción |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Representa un sumidero de salida basado en heap y respaldado por un arreglo, en el que se pueden escribir datos. |
| [ArrayPool](./arraypool/) | Proporciona un pool seguro para subprocesos para reutilizar instancias de arreglos gestionados ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Proporciona métodos auxiliares de estilo extensión para trabajar con buffers. |
| [IBufferWriter](./ibufferwriter/) | Representa un sumidero de datos, en el que un consumidor puede escribir datos. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../system/smartptr/) y use este puntero para pasarlo a funciones como argumento. |
| [MemoryHandle](./memoryhandle/) | Representa un manejador a un bloque de memoria. |
| [MemoryManager](./memorymanager/) | Proporciona una abstracción para gestionar bloques de memoria. |
| [ReadOnlySequence](./readonlysequence/) | Representa una secuencia de elementos que puede estar respaldada ya sea por un único bloque de memoria contiguo o por una lista enlazada de segmentos de memoria contiguos. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Representa un nodo de lista enlazada que contiene un único segmento de memoria contiguo que participa en una [ReadOnlySequence<T>](./readonlysequence/) de varios segmentos. |
| [SearchValues](./searchvalues/) | Proporciona un conjunto inmutable y de solo lectura de valores optimizado para búsquedas eficientes. Los valores se almacenan en un conjunto hash, por lo que [Contains()](./searchvalues/contains/) realiza una búsqueda promedio O(1). |
| [StandardFormat](./standardformat/) | Representa un especificador de formato estándar con una precisión opcional. Envuelve un símbolo de formato (un solo carácter, p. ej., 'D', 'X', 'O' o "\0" para el formato predeterminado) y una precisión opcional en el rango [0, 99]. Este tipo debe asignarse en la pila y pasarse a funciones por valor o por referencia. Nunca use la clase [System::SmartPtr](../system/smartptr/) para gestionar objetos de este tipo. |
## Enums

| Enumeración | Descripción |
| --- | --- |
| [OperationStatus](./operationstatus/) | Representa el estado de una operación que procesa un búfer. |
