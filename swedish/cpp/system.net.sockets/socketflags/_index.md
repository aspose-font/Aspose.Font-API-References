---
title: "System::Net::Sockets::SocketFlags enum"
linktitle: "SocketFlags"
second_title: "Aspose.Font för C++"
description: "System::Net::Sockets::SocketFlags enum. Tillhandahåller konstantvärden för socket-meddelanden i C++."
type: docs
weight: 1400
url: /sv/cpp/system.net.sockets/socketflags/
---
## SocketFlags enum


Tillhandahåller konstanta värden för socketmeddelanden.

```cpp
enum class SocketFlags
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Ingen | 0 | Det finns inga flaggor som används för detta anrop. |
| OutOfBand | 1 | Out-of-band-data bearbetas. |
| Peek | 2 | Titta på ett inkommande meddelande. |
| DontRoute | 4 | Skicka ett meddelande utan att använda routningstabeller. |
| Avkortad | 256 | Ett meddelande är för stort för att rymmas i den angivna bufferten. Det har trunkerats. |
| ControlDataTruncated | 512 | Kontrolldata är större än 64 KB och får inte plats i den interna bufferten. Den har trunkerats. |
| Broadcast | 1024 | Ett broadcast‑paket. |
| Multicast | 2048 | Ett multicast‑paket. |
| Delvis | 32768 | Ett meddelande som skickats eller mottagits delvis. |

## Se även

* Namespace [System::Net::Sockets](../)
* Library [Aspose.Font for C++](../../)
