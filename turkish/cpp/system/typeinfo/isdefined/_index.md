---
title: "System::TypeInfo::IsDefined yöntemi"
linktitle: "IsDefined"
second_title: "Aspose.Font C++ için"
description: "System::TypeInfo::IsDefined yöntemi. UYGULANMADI. Belirtilen tipin veya türetilmiş tiplerinin bir veya daha fazla özniteliğinin bu üye üzerinde C++'de uygulanıp uygulanmadığını gösterir."
type: docs
weight: 4700
url: /tr/cpp/system/typeinfo/isdefined/
---
## TypeInfo::IsDefined method


UYGULANMADI. Belirtilen tipin veya türetilmiş tiplerinin bir veya daha fazla özniteliğinin bu üyeye uygulanıp uygulanmadığını gösterir.

```cpp
bool System::TypeInfo::IsDefined(const TypeInfo &attributeType, bool inherit) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| attributeType | const TypeInfo\& | Aranacak özel öznitelik tipi. Arama türetilmiş tipleri de içerir. |
| inherit | bool | Öznitelikleri bulmak için bu üyenin kalıtım zincirinde arama yapmak istiyorsanız true; aksi takdirde false. Bu parametre özellikler ve olaylar için yok sayılır. |

### ReturnValue

attributeType'ın bir veya daha fazla örneği ya da türetilmiş tiplerinden herhangi biri bu üyeye uygulanmışsa true; aksi takdirde false.

## Ayrıca Bakınız

* Class [TypeInfo](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
