---
title: "Classe System::Text::DecoderFallback"
linktitle: "DecoderFallback"
second_title: "Aspose.Font pour C++"
description: "Classe System::Text::DecoderFallback. Fournit une API de secours pour gérer les erreurs de décodage. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour la passer aux fonctions en tant qu'argument en C++."
type: docs
weight: 600
url: /fr/cpp/system.text/decoderfallback/
---
## DecoderFallback class


Fournit une API de secours pour gérer les erreurs de décodage. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans le pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour la passer aux fonctions en tant qu'argument.

```cpp
class DecoderFallback : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| virtual [CreateFallbackBuffer](./createfallbackbuffer/)() | Obtient le tampon associé à l'algorithme de secours. |
| static [get_ExceptionFallback](./get_exceptionfallback/)() | Obtient l'implémentation de secours d'exception par défaut. |
| virtual [get_MaxCharCount](./get_maxcharcount/)() const | Obtient le nombre maximal de caractères pouvant être renvoyés par le secours. |
| static [get_ReplacementFallback](./get_replacementfallback/)() | Obtient l'implémentation de secours de remplacement par défaut. |
| static [get_StandardSafeFallback](./get_standardsafefallback/)() | Obtient l'implémentation de secours standard sûre par défaut. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
