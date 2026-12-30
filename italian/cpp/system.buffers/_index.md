---
title: "Namespace System::Buffers"
linktitle: "System::Buffers"
second_title: "Aspose.Font per C++"
description: "Come utilizzare il namespace System::Buffers in C++."
type: docs
weight: 2800
url: /it/cpp/system.buffers/
---



## Classi

| Classe | Descrizione |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Rappresenta un sink di output basato su heap e su array, nel quale è possibile scrivere dati. |
| [ArrayPool](./arraypool/) | Fornisce un pool thread-safe per riutilizzare istanze di array gestiti ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Fornisce metodi di supporto in stile estensione per lavorare con i buffer. |
| [IBufferWriter](./ibufferwriter/) | Rappresenta un sink per i dati, nel quale un consumatore può scrivere dati. Gli oggetti di questa classe dovrebbero essere allocati solo usando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò proverà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e usa questo puntatore per passarla alle funzioni come argomento. |
| [MemoryHandle](./memoryhandle/) | Rappresenta un handle a un blocco di memoria. |
| [MemoryManager](./memorymanager/) | Fornisce un'astrazione per la gestione dei blocchi di memoria. |
| [ReadOnlySequence](./readonlysequence/) | Rappresenta una sequenza di elementi che può essere supportata sia da un singolo blocco di memoria contiguo sia da una lista collegata di segmenti di memoria contigui. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Rappresenta un nodo di lista collegata che contiene un singolo segmento di memoria contiguo partecipante a una [ReadOnlySequence<T>](./readonlysequence/) multi-segmento. |
| [SearchValues](./searchvalues/) | Fornisce un set immutabile e di sola lettura di valori ottimizzato per ricerche efficienti. I valori sono memorizzati in un hash set, quindi [Contains()](./searchvalues/contains/) esegue una ricerca media O(1). |
| [StandardFormat](./standardformat/) | Rappresenta un specificatore di formato standard con precisione opzionale. Avvolge un simbolo di formato (un singolo carattere, ad es. 'D', 'X', 'O' o '\\0' per il formato predefinito) e una precisione opzionale nell'intervallo [0, 99]. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non usare mai la classe [System::SmartPtr](../system/smartptr/) per gestire oggetti di questo tipo. |
## Enums

| Enum | Descrizione |
| --- | --- |
| [OperationStatus](./operationstatus/) | Rappresenta lo stato di un'operazione che elabora un buffer. |
