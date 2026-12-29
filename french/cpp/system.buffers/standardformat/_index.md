---
title: "System::Buffers::StandardFormat class"
linktitle: "StandardFormat"
second_title: "Aspose.Font pour C++"
description: "Classe System::Buffers::StandardFormat. Représente un spécificateur de format standard avec une précision optionnelle. Il encapsule un symbole de format (un caractère unique, par ex. ''D'', ''X'', ''O'' ou ''\\\\0'' pour le format par défaut) et une précision optionnelle dans la plage [0, 99]. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe System::SmartPtr pour gérer les objets de ce type en C++."
type: docs
weight: 1000
url: /fr/cpp/system.buffers/standardformat/
---
## StandardFormat class


Représente un spécificateur de format standard avec une précision optionnelle. Il encapsule un symbole de format (un caractère unique, par ex. 'D', 'X', 'O' ou '\\0' pour le format par défaut) et une précision optionnelle dans la plage [0, 99]. Ce type doit être alloué sur la pile et passé aux fonctions par valeur ou par référence. N'utilisez jamais la classe [System::SmartPtr](../../system/smartptr/) pour gérer les objets de ce type.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Détermine si l'instance actuelle est égale à celle spécifiée. |
| [get_Format](./get_format/)() const | Obtient le symbole de format standard. |
| [get_IsDefault](./get_isdefault/)() const | Détermine si cette instance représente le format par défaut. |
| [get_Precision](./get_precision/)() const | Obtient la précision (nombre de chiffres) pour ce format, ou NoPrecision si aucune. |
| [GetHashCode](./gethashcode/)() const | Renvoie un code de hachage pour le [StandardFormat](./) actuel. |
| [StandardFormat](./standardformat/)() | Construit un [StandardFormat](./) par défaut qui représente le format par défaut. |
| explicit [StandardFormat](./standardformat/)(char_t) | Construit un [StandardFormat](./) avec le symbole de format spécifié et aucune précision. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Construit un [StandardFormat](./) avec le symbole de format spécifié et une précision. |
| [ToString](./tostring/)() const | Renvoie une représentation sous forme de chaîne du [StandardFormat](./) actuel. Les instances de format par défaut sont représentées par "default" ; sinon la représentation est le symbole de format éventuellement suivi de la précision, par ex. "X", "X4", "O". |
## Champs

| Champ | Description |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | Le symbole utilisé pour représenter le format par défaut. Une instance dont le Format est égal à cette valeur (et dont la Précision est égale à NoPrecision) est considérée comme par défaut. |
| static constexpr [NoPrecision](./noprecision/) | La valeur maximale de précision qui peut être spécifiée. Une précision égale à cette valeur signifie "aucune précision explicite". |
## Voir aussi

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
