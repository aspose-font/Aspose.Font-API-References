---
title: "System::Reflection::ParameterInfo class"
linktitle: "ParameterInfo"
second_title: "Aspose.Font pour C++"
description: "System::Reflection::ParameterInfo class. Découvre les attributs d'un paramètre et fournit l'accès aux métadonnées du paramètre. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne jamais créer d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument en C++."
type: docs
weight: 1000
url: /fr/cpp/system.reflection/parameterinfo/
---
## ParameterInfo class


Découvre les attributs d'un paramètre et fournit l'accès aux métadonnées du paramètre. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne jamais créer d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans le pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument.

```cpp
class ParameterInfo : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_DefaultValue](./get_defaultvalue/)() const | Obtient la valeur par défaut du paramètre. |
| [get_IsIn](./get_isin/)() const | Obtient une valeur indiquant si c’est un paramètre d’entrée. |
| [get_IsOptional](./get_isoptional/)() const | Obtient une valeur indiquant si ce paramètre est optionnel. |
| [get_IsOut](./get_isout/)() const | Obtient une valeur indiquant si c’est un paramètre de sortie. |
| [get_IsRetval](./get_isretval/)() const | Obtient une valeur indiquant si c’est un paramètre Retval. |
| [get_Name](./get_name/)() const | Obtient le nom du paramètre. |
| [get_ParameterType](./get_parametertype/)() const | Obtient le type de ce paramètre. |
| [get_Position](./get_position/)() const | Obtient la position indexée à zéro du paramètre dans la liste formelle des paramètres. |
| [ParameterInfo](./parameterinfo/)() | Initialise une nouvelle instance de la classe [ParameterInfo](./). |
| [ParameterInfo](./parameterinfo/)(const String\&, int, const TypeInfo\&) | Initialise une nouvelle instance de la classe [ParameterInfo](./). |
| [SetName](./setname/)(const String\&) | Définit le nom du paramètre. |
| [SetOptional](./setoptional/)(bool) | Définit le drapeau optionnel. |
| [SetParameterType](./setparametertype/)(const TypeInfo\&) | Définit le type du paramètre. |
| [SetPosition](./setposition/)(int) | Définit la position du paramètre dans la liste des paramètres. |
| [ToString](./tostring/)() const override | Renvoie une chaîne qui représente le [ParameterInfo](./) actuel. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Reflection](../)
* Library [Aspose.Font for C++](../../)
