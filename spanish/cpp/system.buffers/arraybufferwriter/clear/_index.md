---
title: "System::Buffers::ArrayBufferWriter::Clear método"
linktitle: "Borrar"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayBufferWriter::Clear método. Borra los datos escritos en el búfer subyacente en C++."
type: docs
weight: 300
url: /es/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Borra los datos escritos en el búfer subyacente.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Observaciones



Debe restablecer o borrar el [ArrayBufferWriter](../) antes de intentar reutilizarlo.

El método ResetWrittenCount es más rápido ya que solo pone a cero el índice del escritor, mientras que el método Clear además pone a cero el contenido del búfer subyacente.

## Ver también

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
