---
title: "System::Diagnostics::TraceListenerCollection classe"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font pour C++"
description: "System::Diagnostics::TraceListenerCollection classe. Fournit une liste d'objets TraceListener. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument en C++."
type: docs
weight: 900
url: /fr/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Fournit une liste d'objets [TraceListener](../tracelistener/). Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans le pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le passer aux fonctions en tant qu'argument.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Ajoute un écouteur à la fin de la liste. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Ajoute un tableau d'écouteurs à la fin de la liste. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Ajoute le contenu d'une autre collection d'écouteurs à la fin de la liste. |
| [AddRange](./addrange/)(IEnumerablePtr) | Données RTTI. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Définit l'écouteur à la position spécifiée. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Insère l'écouteur à la position spécifiée. |
| [TraceListenerCollection](./tracelistenercollection/)() | Construit une collection vide. |
## Voir aussi

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
