---
title: "System::Data::DataRow::GetChildRows méthode"
linktitle: "GetChildRows"
second_title: "Aspose.Font pour C++"
description: "System::Data::DataRow::GetChildRows méthode. Obtient les lignes considérées comme enfants via la relation spécifiée en C++."
type: docs
weight: 200
url: /fr/cpp/system.data/datarow/getchildrows/
---
## DataRow::GetChildRows method


Obtient les lignes qui sont considérées comme enfants via la relation spécifiée.

```cpp
System::ArrayPtr<System::SharedPtr<System::Data::DataRow>> System::Data::DataRow::GetChildRows(const System::SharedPtr<System::Data::DataRelation> &relation)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| relation | const System::SharedPtr\<System::Data::DataRelation\>\& | Objet de relation pour spécifier la relation entre la ligne parent et la ligne enfant. |

### ReturnValue

[Array](../../../system/array/) of child rows retreived.

## Voir aussi

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DataRow](../)
* Class [DataRelation](../../datarelation/)
* Class [DataRow](../)
* Namespace [System::Data](../../)
* Library [Aspose.Font for C++](../../../)
