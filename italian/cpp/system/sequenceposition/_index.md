---
title: "classe System::SequencePosition"
linktitle: "SequencePosition"
second_title: "Aspose.Font per C++"
description: "classe System::SequencePosition. Rappresenta la posizione di un elemento in una sequenza. Avvolge un riferimento a un oggetto segmento (solitamente contenuto in una ReadOnlySequence) e un offset intero in quel segmento. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe System::SmartPtr per gestire oggetti di questo tipo in C++."
type: docs
weight: 6300
url: /it/cpp/system/sequenceposition/
---
## SequencePosition class


Rappresenta la posizione di un elemento in una sequenza. Avvolge un riferimento a un oggetto segmento (solitamente contenuto in una ReadOnlySequence) e un offset intero in quel segmento. Questo tipo dovrebbe essere allocato sullo stack e passato alle funzioni per valore o per riferimento. Non utilizzare mai la classe [System::SmartPtr](../smartptr/) per gestire oggetti di questo tipo.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | Determina se l'attuale [SequencePosition](./) e quello specificato rappresentano la stessa posizione. |
| [GetHashCode](./gethashcode/)() const | Restituisce un codice hash per l'attuale [SequencePosition](./). |
| [GetInteger](./getinteger/)() const | Ottiene l'offset intero che accompagna il segmento di riferimento. |
| [GetObject](./getobject/)() const | Ottiene il riferimento al segmento verso cui punta questa posizione. |
| [SequencePosition](./sequenceposition/)() | Costruisce un [SequencePosition](./) predefinito che non fa riferimento a nessun segmento. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | Costruisce un [SequencePosition](./) che identifica il riferimento al segmento specificato. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | Costruisce un [SequencePosition](./) che identifica il riferimento al segmento specificato e un offset intero all'interno di quel segmento. |
## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
