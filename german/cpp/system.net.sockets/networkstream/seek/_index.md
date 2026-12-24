---
title: "System::Net::Sockets::NetworkStream::Seek method"
linktitle: "Seek"
second_title: "Aspose.Font für C++"
description: "System::Net::Sockets::NetworkStream::Seek method. Legt die Position des vom aktuellen Objekt dargestellten Streams in C++ fest."
type: docs
weight: 2000
url: /de/cpp/system.net.sockets/networkstream/seek/
---
## NetworkStream::Seek method


Setzt die Position des Streams, die vom aktuellen Objekt repräsentiert wird.

```cpp
int64_t System::Net::Sockets::NetworkStream::Seek(int64_t offset, IO::SeekOrigin origin) override
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Versatz | int64_t | Der Byteversatz relativ zu einer durch **origin** angegebenen Position |
| origin | IO::SeekOrigin | Gibt die Position an, von der aus und die Richtung, in die der Versatz berechnet wird |

### ReturnValue

Die neue Position des Streams

## Siehe auch

* Enum [SeekOrigin](../../../system.io/seekorigin/)
* Class [NetworkStream](../)
* Namespace [System::Net::Sockets](../../)
* Library [Aspose.Font for C++](../../../)
