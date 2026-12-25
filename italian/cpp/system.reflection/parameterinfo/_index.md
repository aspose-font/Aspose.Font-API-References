---
title: "System::Reflection::ParameterInfo class"
linktitle: "ParameterInfo"
second_title: "Aspose.Font per C++"
description: "System::Reflection::ParameterInfo class. Scopre gli attributi di un parametro e fornisce l'accesso ai metadati del parametro. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 1000
url: /it/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Scopre gli attributi di un parametro e fornisce l'accesso ai metadati del parametro. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento.

```cpp
class ParameterInfo : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Ottiene il valore predefinito del parametro. |
| [get_IsIn](./get_isin/)() const | Restituisce un valore che indica se questo è un parametro di input. |
| [get_IsOptional](./get_isoptional/)() const | Restituisce un valore che indica se questo parametro è opzionale. |
| [get_IsOut](./get_isout/)() const | Restituisce un valore che indica se questo è un parametro di output. |
| [get_IsRetval](./get_isretval/)() const | Restituisce un valore che indica se questo è un parametro Retval. |
| [get_Name](./get_name/)() const | Restituisce il nome del parametro. |
| [get_ParameterType](./get_parametertype/)() const | Restituisce il tipo di questo parametro. |
| [get_Position](./get_position/)() const | Restituisce la posizione a base zero del parametro nell'elenco dei parametri formali. |
| [ParameterInfo](./parameterinfo/)() | Inizializza una nuova istanza della classe [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Inizializza una nuova istanza della classe [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Imposta il nome del parametro. |
| [SetOptional](./setoptional/)(bool) | Imposta il flag opzionale. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Imposta il tipo del parametro. |
| [SetPosition](./setposition/)(int) | Imposta la posizione del parametro nell'elenco dei parametri. |
| [ToString](./tostring/)() const override | Restituisce una stringa che rappresenta l'attuale [ParameterInfo](./). |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
