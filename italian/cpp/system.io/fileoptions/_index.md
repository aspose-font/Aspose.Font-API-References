---
title: "System::IO::FileOptions enum"
linktitle: "FileOptions"
second_title: "Aspose.Font per C++"
description: "System::IO::FileOptions enum. Rappresenta opzioni avanzate per la creazione di oggetti FileStream in C++."
type: docs
weight: 3200
url: /it/cpp/system.io/fileoptions/
---
## FileOptions enum


Rappresenta opzioni avanzate per la creazione di oggetti [FileStream](../filestream/).

```cpp
enum class FileOptions
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| Nessuno | 0 | Nessuna opzione aggiuntiva. |
| Encrypted | 16384 | Il file è crittografato. NON IMPLEMENTATO. |
| DeleteOnClose | 67108864 | Il file dovrebbe essere eliminato automaticamente quando non è più in uso. |
| SequentialScan | 134217728 | Il file dovrebbe essere accessibile sequenzialmente. |
| RandomAccess | 268435456 | Il file è accessibile in modo casuale. |
| Asynchronous | 1073741824 | Il file può essere usato per operazioni I/O asincrone. |
| WriteThrough | n/a | Tutte le scritture dovrebbero andare direttamente al disco bypassando qualsiasi cache intermedia. |

## Vedi anche

* Namespace [System::IO](../)
* Library [Aspose.Font for C++](../../)
