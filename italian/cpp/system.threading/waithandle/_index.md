---
title: "classe System::Threading::WaitHandle"
linktitle: "WaitHandle"
second_title: "Aspose.Font per C++"
description: "Classe System::Threading::WaitHandle. Classe base del primitivo di attesa. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() . Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 2000
url: /it/cpp/system.threading/waithandle/
---
## WaitHandle class


Classe base del primitivo di attesa. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) . Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e usa questo puntatore per passarlo alle funzioni come argomento.

```cpp
class WaitHandle : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [Close](./close/)() | Rilascia qualsiasi risorsa associata al handle. |
| [get_Handle](./get_handle/)() | Ottiene il handle. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, int) | Informazioni RTTI. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, TimeSpan) | Attende che tutti i handle vengano attivati. |
| static [WaitAll](./waitall/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&) | Attende che tutti i handle vengano attivati. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, int) | Attende che uno qualsiasi dei handle venga attivato. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&, TimeSpan) | Attende che uno qualsiasi dei handle venga attivato. |
| static [WaitAny](./waitany/)(const System::ArrayPtr\<System::SharedPtr\<WaitHandle\>\>\&) | Attende che uno qualsiasi dei handle venga attivato. |
| virtual [WaitOne](./waitone/)() | Attende che il handle venga attivato per un periodo illimitato. |
| virtual [WaitOne](./waitone/)(int) | Attende che il handle venga attivato. |
| virtual [WaitOne](./waitone/)(TimeSpan) | Attende che il handle venga attivato. |
| virtual [WaitOne](./waitone/)(int, bool) | Attende che il handle venga attivato. |
| virtual [~WaitHandle](./~waithandle/)() | Distruttore. |
## Campi

| Campo | Descrizione |
| --- | --- |
| static [WaitTimeout](./waittimeout/) | Valore speciale da restituire dalla funzione, altrimenti restituisce l'indice dell'oggetto segnalato nell'array, se il timeout scade e nulla segnala. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
