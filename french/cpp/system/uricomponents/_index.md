---
title: "System::UriComponents enum"
linktitle: "UriComponents"
second_title: "Aspose.Font pour C++"
description: "System::UriComponents enum. Représente les composants URI en C++."
type: docs
weight: 9900
url: /fr/cpp/system/uricomponents/
---
## UriComponents enum


Représente les composants d’un URI.

```cpp
enum class UriComponents
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Schéma | 1 | Les données Scheme. |
| UserInfo | 2 | Les données UserInfo. |
| Host | 4 | Les données Host. |
| Port | 8 | Les données Port. |
| SchemeAndServer | n/a | Les données Scheme, Host et Port. |
| Chemin | 16 | Les données LocalPath. |
| Requête | 32 | Les données Query. |
| PathAndQuery | n/a | Les données LocalPath et Query. |
| HttpRequestUrl | n/a | Les données Scheme, Host, Port, Query et LocalPath. |
| Fragment | 64 | Les données Fragment. |
| AbsoluteUri | n/a | Les données Scheme, Host, Port, Quer, LocalPath et Fragment. |
| StrongPort | 128 | Les données Port; si les données du port ne sont pas présentes dans le [Uri](../uri/) et qu’un port par défaut a été attribué au Scheme, le port par défaut est renvoyé; s’il n’y a pas de port par défaut, -1 est renvoyé. |
| HostAndPort | n/a | Les données Host et Port; si les données du port ne sont pas présentes dans le [Uri](../uri/) et qu’un port par défaut a été attribué au Scheme, le port par défaut est renvoyé. S’il n’y a pas de port par défaut, -1 est renvoyé. |
| StrongAuthority | n/a | Les données UserInfo, Host et Port. Si aucune donnée de port n’est présente dans le [Uri](../uri/) et qu’un port par défaut a été attribué au Scheme, le port par défaut est renvoyé. S’il n’y a pas de port par défaut, -1 est renvoyé. |
| NormalizedHost | 256 |  |
| KeepDelimiter | 1073741824 | Spécifie que le délimiteur doit être inclus. |
| SerializationInfoString | n/a | Le contexte complet [Uri](../uri/) nécessaire aux sérialiseurs [Uri](../uri/). Le contexte inclut la portée IPv6. |

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
