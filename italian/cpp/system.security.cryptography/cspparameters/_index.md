---
title: "System::Security::Cryptography::CspParameters classe"
linktitle: "CspParameters"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::CspParameters class. Parametri del provider di servizi crittografici. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare tale puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 700
url: /it/cpp/system.security.cryptography/cspparameters/
---
## CspParameters class


Parametri del provider di servizi crittografici. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare tale puntatore per passarla alle funzioni come argomento.

```cpp
class CspParameters : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [CspParameters](./cspparameters/)() | Costruttore. |
| [CspParameters](./cspparameters/)(int) | Costruttore. |
| [CspParameters](./cspparameters/)(int, const System::String\&) | Costruttore. |
| [CspParameters](./cspparameters/)(int, const System::String\&, const System::String\&) | Costruttore. |
## Campi

| Campo | Descrizione |
| --- | --- |
| [KeyContainerName](./keycontainername/) | Informazioni RTTI. |
| [KeyNumber](./keynumber/) | Specifica se la chiave asimmetrica è una chiave di firma o di scambio. |
| [ProviderName](./providername/) | Nome CSP. |
| [ProviderType](./providertype/) | Tipo CSP. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
