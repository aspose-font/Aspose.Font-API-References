---
title: "System::Text::EncodingProvider::GetEncoding metod"
linktitle: "GetEncoding"
second_title: "Aspose.Font för C++"
description: "System::Text::EncodingProvider::GetEncoding metod. Hämtar kodningen som är associerad med det angivna namnet i C++."
type: docs
weight: 100
url: /sv/cpp/system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String\&) method


Hämtar kodningen som är associerad med det angivna namnet.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | const String\& | Namnet på kodningen som ska hämtas. |

### ReturnValue

En delad pekare till [Encoding](../../encoding/)-objektet som är associerat med det angivna namnet, eller nullptr om kodningen inte stöds av denna leverantör.
## Anmärkningar



Denna metod är avsedd att överskuggas i en avledd klass.

## Se även

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncodingProvider::GetEncoding(int) method


Hämtar kodningen som är associerad med den angivna kodsidens identifierare.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodningssida | int | Kodsidans identifierare för kodningen som ska hämtas. |

### ReturnValue

En delad pekare till [Encoding](../../encoding/) objektet som är associerat med den angivna kodningssidan, eller nullptr om kodningen inte stöds av denna leverantör.
## Anmärkningar



Denna metod är avsedd att överskuggas i en avledd klass.

## Se även

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
