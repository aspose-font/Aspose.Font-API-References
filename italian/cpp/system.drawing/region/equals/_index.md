---
title: "Metodo System::Drawing::Region::Equals"
linktitle: "Equals"
second_title: "Aspose.Font per C++"
description: "Metodo System::Drawing::Region::Equals. Determina se la regione specificata è identica alla regione rappresentata dall'oggetto corrente sulla superficie di disegno specificata in C++."
type: docs
weight: 600
url: /it/cpp/system.drawing/region/equals/
---
## Region::Equals method


Determina se la regione specificata è identica alla regione rappresentata dall'oggetto corrente sulla superficie di disegno specificata.

```cpp
bool System::Drawing::Region::Equals(const SharedPtr<Region> &r, const SharedPtr<Graphics> &g)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| r | const SharedPtr\<Region\>\& | La regione da confrontare con questa regione |
| g | const SharedPtr\<Graphics\>\& | Una superficie di disegno |

### ReturnValue

True se l'interno della regione specificata è identico all'interno della regione rappresentata dall'oggetto corrente quando viene applicata la trasformazione associata al parametro **g**; altrimenti - false

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Region](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
