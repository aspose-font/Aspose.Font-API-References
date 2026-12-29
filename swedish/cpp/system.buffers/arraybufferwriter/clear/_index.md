---
title: "System::Buffers::ArrayBufferWriter::Clear metod"
linktitle: "Rensa"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayBufferWriter::Clear metod. Rensar den data som har skrivits till den underliggande bufferten i C++."
type: docs
weight: 300
url: /sv/cpp/system.buffers/arraybufferwriter/clear/
---
## ArrayBufferWriter::Clear method


Rensar data som skrivits till den underliggande bufferten.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Clear()
```

## Anmärkningar



Du måste återställa eller rensa [ArrayBufferWriter](../) innan du försöker återanvända den.

ResetWrittenCount‑metoden är snabbare eftersom den bara sätter skrivarens index till noll, medan Clear‑metoden dessutom nollställer innehållet i den underliggande bufferten.

## Se även

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
