---
title: "Namespace System::Text::RegularExpressions"
linktitle: "System::Text::RegularExpressions"
second_title: "Aspose.Font per C++"
description: "Come utilizzare il namespace System::Text::RegularExpressions in C++."
type: docs
weight: 7900
url: /it/cpp/system.text.regularexpressions/
---



## Classi

| Classe | Descrizione |
| --- | --- |
| [Capture](./capture/) | Risultato della corrispondenza di una singola sottoespressione. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [CaptureCollection](./capturecollection/) | Elenco delle catture effettuate da un singolo gruppo di acquisizione. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [Group](./group/) | Risultato della corrispondenza effettuata da un singolo gruppo di acquisizione. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [GroupCollection](./groupcollection/) | Elenco dei gruppi di cattura in una singola corrispondenza. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [GroupCollectionPtr](./groupcollectionptr/) | Puntatore alla collezione [Group](./group/). Questo tipo è un puntatore per gestire l'eliminazione di altri oggetti. Deve essere allocato sullo stack e passato alle funzioni sia per valore sia per riferimento const. |
| [Match](./match/) | Corrispondenza [Single](../system/single/) di regexp su stringa. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [MatchCollection](./matchcollection/) | Collezione di corrispondenze ottenute applicando ripetutamente regexp a una stringa. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
| [Regex](./regex/) | Espressione regolare che segue una sintassi simile a C#. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento. |
## Enums

| Enum | Descrizione |
| --- | --- |
| [RegexOptions](./regexoptions/) | Opzioni [Regex](./regex/). |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [CaptureCollectionPtr](./capturecollectionptr/) | Puntatore alla collezione di catture. |
| [CapturePtr](./captureptr/) | Puntatore a un singolo oggetto di cattura. |
| [GroupPtr](./groupptr/) | Puntatore al gruppo. |
| [MatchCollectionPtr](./matchcollectionptr/) | Puntatore alla collezione [Match](./match/). |
| [MatchEvaluator](./matchevaluator/) | Tipo delegate per valutare la corrispondenza. |
| [MatchPtr](./matchptr/) | Puntatore [Match](./match/). |
| [RegexPtr](./regexptr/) | Puntatore [Regex](./regex/). |
| [UStringPtr](./ustringptr/) | UnicodeString condiviso per evitare copie. |
