---
title: "System::Uri::MakeRelativeUri metod"
linktitle: "MakeRelativeUri"
second_title: "Aspose.Font för C++"
description: "System::Uri::MakeRelativeUri metod. Bestämmer skillnaden mellan URI:er som representeras av det aktuella och det angivna Uri-objektet i C++."
type: docs
weight: 3100
url: /sv/cpp/system/uri/makerelativeuri/
---
## Uri::MakeRelativeUri method


Bestämmer skillnaden mellan URI:er som representeras av det aktuella och det angivna [Uri](../) objekten.

```cpp
SharedPtr<Uri> System::Uri::MakeRelativeUri(const SharedPtr<Uri> &uri)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uri | const SharedPtr\<Uri\>\& | Jämförelsetalet |

### ReturnValue

Om värdnamnet och schemat för de URI:er som representeras av det aktuella objektet och **toUri** är samma, returnerar den här metoden en relativ [Uri](../) som, när den läggs till den aktuella URI-instansen, ger **toUri**. Om värdnamnet eller schemat är olika, returnerar den här metoden ett [Uri](../)-objekt som representerar **uri**-parametern.

## Se även

* Typedef [SharedPtr](../../sharedptr/)
* Class [Uri](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
