---
title: "System::Xml::Schema::XmlSeverityType enum"
linktitle: "XmlSeverityType"
second_title: "Aspose.Font per C++"
description: "System::Xml::Schema::XmlSeverityType enum. Rappresenta la gravità dell'evento di validazione in C++."
type: docs
weight: 8100
url: /it/cpp/system.xml.schema/xmlseveritytype/
---
## XmlSeverityType enum


Rappresenta la gravità dell'evento di validazione.

```cpp
enum class XmlSeverityType
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Error | 0 | Indica che si è verificato un errore di validazione durante la convalida del documento di istanza. Questo si applica alle definizioni di tipo documento (DTD) e agli schemi del linguaggio di definizione XML [Schema](../) (XSD). Le restrizioni di validità del World Wide [Web](../../system.web/) Consortium (W3C) sono considerate errori. Se non è stato creato alcun gestore di eventi di validazione, gli errori generano un'eccezione. |
| Warning | 1 | Indica che si è verificato un evento di validazione che non è un errore. Un avviso viene tipicamente emesso quando non esiste un DTD o un [Schema](../) XML per convalidare un determinato elemento o attributo. A differenza degli errori, gli avvisi non generano un'eccezione se non esiste un gestore di eventi di validazione. |

## Vedi anche

* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
