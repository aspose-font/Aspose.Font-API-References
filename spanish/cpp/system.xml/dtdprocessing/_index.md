---
title: "System::Xml::DtdProcessing enum"
linktitle: "DtdProcessing"
second_title: "Aspose.Font para C++"
description: "System::Xml::DtdProcessing enum. Especifica las opciones para procesar DTDs. La enumeración DtdProcessing es utilizada por la clase XmlReaderSettings en C++."
type: docs
weight: 4700
url: /es/cpp/system.xml/dtdprocessing/
---
## DtdProcessing enum


Especifica las opciones para procesar DTDs. La enumeración [DtdProcessing](./) es utilizada por la clase [XmlReaderSettings](../xmlreadersettings/).

```cpp
enum class DtdProcessing
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Prohibit | 0 | Especifica que cuando se encuentra un DTD, se lanza una [XmlException](../xmlexception/) con un mensaje que indica que los DTDs están prohibidos. Este es el comportamiento predeterminado. |
| Ignorar | 1 | Hace que el elemento DOCTYPE sea ignorado. No se procesa ningún DTD, y el DTD/DOCTYPE se pierde en la salida. |
| Analizar | 2 | Usado para analizar DTDs. |

## Ver también

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
