---
title: "Metodo System::Xml::Xsl::XsltArgumentList::GetParam"
linktitle: "GetParam"
second_title: "Aspose.Font per C++"
description: "Metodo System::Xml::Xsl::XsltArgumentList::GetParam. Restituisce il parametro associato al nome qualificato dallo spazio dei nomi in C++."
type: docs
weight: 600
url: /it/cpp/system.xml.xsl/xsltargumentlist/getparam/
---
## XsltArgumentList::GetParam method


Restituisce il parametro associato al nome qualificato dello spazio dei nomi.

```cpp
SharedPtr<Object> System::Xml::Xsl::XsltArgumentList::GetParam(const String &name, const String &namespaceUri)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| name | const String\& | Il nome del parametro. [XsltArgumentList](../) non verifica che il nome fornito sia un nome locale valido; tuttavia, il nome non può essere **nullptr**. |
| namespaceUri | const String\\& | L'URI dello spazio dei nomi associato al parametro. |

### ReturnValue

L'oggetto parametro o **nullptr** se non è stato trovato.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [String](../../../system/string/)
* Class [XsltArgumentList](../)
* Namespace [System::Xml::Xsl](../../)
* Library [Aspose.Font for C++](../../../)
