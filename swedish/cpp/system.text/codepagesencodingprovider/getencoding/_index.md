---
title: "System::Text::CodePagesEncodingProvider::GetEncoding metod"
linktitle: "GetEncoding"
second_title: "Aspose.Font för C++"
description: "System::Text::CodePagesEncodingProvider::GetEncoding metod. Hämtar kodningen som är associerad med det angivna namnet i C++."
type: docs
weight: 200
url: /sv/cpp/system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String\&) method


Hämtar kodningen som är associerad med det angivna namnet.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | const String\& | Namnet på kodningen som ska hämtas. |

### ReturnValue

En delad pekare till [Encoding](../../encoding/)-objektet som är associerat med det angivna namnet, eller nullptr om kodningen inte stöds av denna leverantör.
## Anmärkningar



Åsidosätter basklassens metod för att tillhandahålla kodsidsspecifik kodningsupplösning.

## Se även

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## CodePagesEncodingProvider::GetEncoding(int) method


Hämtar kodningen som är associerad med den angivna kodsidens identifierare.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| kodningssida | int | Kodsidans identifierare för kodningen som ska hämtas. |

### ReturnValue

En delad pekare till [Encoding](../../encoding/) objektet som är associerat med den angivna kodningssidan, eller nullptr om kodningen inte stöds av denna leverantör.
## Anmärkningar



Åsidosätter basklassens metod för att tillhandahålla kodsidsspecifik kodningsupplösning.

## Se även

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
