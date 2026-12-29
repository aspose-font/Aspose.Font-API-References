---
title: "Método System::Xml::XmlTextReader::LookupNamespace"
linktitle: "LookupNamespace"
second_title: "Aspose.Font para C++"
description: "Método System::Xml::XmlTextReader::LookupNamespace. Resuelve un prefijo de espacio de nombres en el alcance del elemento actual en C++."
type: docs
weight: 3700
url: /es/cpp/system.xml/xmltextreader/lookupnamespace/
---
## XmlTextReader::LookupNamespace method


Resuelve un prefijo de espacio de nombres en el alcance del elemento actual.

```cpp
String System::Xml::XmlTextReader::LookupNamespace(const String &prefix) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| prefijo | const String\& | El prefijo cuyo URI de espacio de nombres deseas resolver. Para coincidir con el espacio de nombres predeterminado, pasa una cadena vacía. Esta cadena no necesita ser atomizada. |

### ReturnValue

El URI del espacio de nombres al que se asigna el prefijo o **nullptr** si no se encuentra un prefijo coincidente.

## Ver también

* Class [String](../../../system/string/)
* Class [XmlTextReader](../)
* Namespace [System::Xml](../../)
* Library [Aspose.Font for C++](../../../)
