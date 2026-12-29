---
title: "System::Security::Cryptography::HashAlgorithm class"
linktitle: "HashAlgorithm"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::HashAlgorithm class. Classe base per gli algoritmi di hashing. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 1600
url: /it/cpp/system.security.cryptography/hashalgorithm/
---
## HashAlgorithm class


Classe base per gli algoritmi di hashing. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class HashAlgorithm : public System::Security::Cryptography::ICryptoTransform
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [ComputeHash](./computehash/)(const ArrayPtr\<uint8_t\>\&) | Esegue l'hash del buffer. |
| [ComputeHash](./computehash/)(const ArrayPtr\<uint8_t\>\&, int, int) | Esegue l'hash di una porzione del buffer. |
| [ComputeHash](./computehash/)(SharedPtr\<IO::Stream\> const\&) | Legge lo stream fino alla fine e calcola l'hash per i dati letti. |
| static [Create](./create/)(const String\&) | Crea un algoritmo di hash basato sul nome. |
| virtual [get_Hash](./get_hash/)() | Ottiene il valore del codice hash calcolato. |
| virtual [get_HashSize](./get_hashsize/)() | Ottiene la dimensione del valore hash calcolato in byte. |
| [get_InputBlockSize](./get_inputblocksize/)() override | Dimensione del blocco di input. |
| [get_OutputBlockSize](./get_outputblocksize/)() override | Dimensione del blocco di output. |
| virtual [Initialize](./initialize/)() | Reimposta l'hash in stato iniziale. |
| [TransformBlock](./transformblock/)(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<uint8_t\>, int) override | Elabora un blocco di dati e copia i dati nell'array di output. |
| [TransformFinalBlock](./transformfinalblock/)(ArrayPtr\<uint8_t\>, int, int) override | Elabora l'ultimo blocco di dati e calcola l'hash. |
| virtual [~HashAlgorithm](./~hashalgorithm/)() | Distruttore. |
## Vedi anche

* Class [ICryptoTransform](../icryptotransform/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
