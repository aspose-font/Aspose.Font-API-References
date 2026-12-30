---
title: "Enumeración System::Xml::WriteState"
linktitle: "WriteState"
second_title: "Aspose.Font para C++"
description: "Enumeración System::Xml::WriteState. Especifica el estado del XmlWriter en C++."
type: docs
weight: 5700
url: /es/cpp/system.xml/writestate/
---
## WriteState enum


Especifica el estado del [XmlWriter](../xmlwriter/).

```cpp
enum class WriteState
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Start | 0 | Indica que el método XmlWriter::Write aún no ha sido llamado. |
| Prolog | 1 | Indica que se está escribiendo el prólogo. |
| Element | 2 | Indica que se está escribiendo una etiqueta de inicio de elemento. |
| Attribute | 3 | Indica que se está escribiendo un valor de atributo. |
| Content | 4 | Indica que se ha llamado al método [XmlWriter::Close](../xmlwriter/close/). |
| Closed | 5 | Se ha lanzado una excepción, lo que ha dejado al [XmlWriter](../xmlwriter/) en un estado inválido. Puedes llamar al método [XmlWriter::Close](../xmlwriter/close/) para colocar al [XmlWriter](../xmlwriter/) en el estado [WriteState::Closed](./). Cualquier otra llamada a un método de [XmlWriter](../xmlwriter/) produce una InvalidOperationException. |
| Error | 6 | Clase System::Xml::XmlNodeReader |

## Ver también

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
