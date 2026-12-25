---
title: "System::Net::Sockets::IOControlCode enum"
linktitle: "IOControlCode"
second_title: "Aspose.Font pour C++"
description: "System::Net::Sockets::IOControlCode enum. Énumère les codes de contrôle d'E/S en C++."
type: docs
weight: 900
url: /fr/cpp/system.net.sockets/iocontrolcode/
---
## IOControlCode enum


Énumère les codes de contrôle [IO](../../system.io/).

```cpp
enum class IOControlCode : int64_t
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| AsyncIO | -2147195267 | Active ou désactive le mode d'E/S asynchrone du socket. |
| NonBlockingIO | -2147195266 | Marque le socket comme non bloquant. |
| DataToRead | 1074030207 | Renvoie le nombre d'octets disponibles en lecture. |
| OobDataRead | 1074033415 | Renvoie des informations sur les données hors bande en attente de réception. |
| AssociateHandle | -2013265919 | Associe cette socket au handle spécifié d'une interface compagnon. |
| EnableCircularQueuing | 671088642 | Remplace le datagramme le plus ancien en file d'attente par un nouveau lorsqu les files d'attente de messages entrants sont pleines. |
| Flush | 671088644 | Supprime le contenu actuel de la file d'envoi associée à cette socket. |
| GetBroadcastAddress | 1207959557 | Renvoie une structure SOCKADDR contenant l'adresse de diffusion pour la famille d'adresses de la socket actuelle. |
| GetExtensionFunctionPointer | -939524090 | Récupère un pointeur vers la fonction d'extension spécifiée prise en charge par le fournisseur de services associé. |
| GetQos | -939524089 | Récupère la structure QOS associée à la socket. |
| GetGroupQos | -939524088 | Renvoie les attributs QOS pour le groupe de sockets. |
| MultipointLoopback | -2013265911 | Contrôler si les données envoyées par une application sur l'ordinateur local (pas nécessairement par le même socket) dans une session multicast seront reçues par un socket rejoint au groupe de destination multicast sur l'interface de bouclage. |
| MulticastScope | -2013265910 | Contrôler le nombre de fois qu'un paquet multicast peut être retransmis par un routeur, également appelé TTL ou compteur de sauts. |
| SetQos | -2013265909 | Définir les attributs QOS pour le socket. |
| SetGroupQos | -2013265908 | Définir les attributs QOS pour le groupe de sockets. |
| TranslateHandle | -939524083 | Retourner un handle pour le socket qui est valide dans le contexte d'une interface compagnon. |
| RoutingInterfaceQuery | -939524076 | Retourner les adresses d'interface qui peuvent être utilisées pour se connecter à l'adresse distante spécifiée. |
| RoutingInterfaceChange | -2013265899 | Activer la réception d'une notification lorsque l'interface locale utilisée pour accéder à un point d'extrémité distant change. |
| AddressListQuery | 1207959574 | Retourner la liste des interfaces locales auxquelles le socket peut se lier. |
| AddressListChange | 671088663 | Activer la réception d'une notification lorsque la liste des interfaces locales pour la famille de protocoles du socket change. |
| QueryTargetPnpHandle | 1207959576 | Récupérer le handle SOCKET du fournisseur sous-jacent. |
| NamespaceChange | -2013265895 | Contrôler si le socket reçoit une notification lorsqu'une requête d'espace de noms devient invalide. |
| AddressListSort | -939524071 | Trier une liste d'adresses de destination IPv6 et IPv4 afin de déterminer la meilleure adresse disponible pour établir une connexion. |
| ReceiveAll | -1744830463 | Activer la réception de tous les paquets IPv4 sur le réseau. |
| ReceiveAllMulticast | -1744830462 | Activer la réception de tous les paquets IPv4 multicast sur le réseau. |
| ReceiveAllIgmpMulticast | -1744830461 | Activer la réception de tous les paquets IGMP sur le réseau. |
| KeepAliveValues | -1744830460 | Contrôler l'envoi de paquets TCP keep-alive et l'intervalle auquel ils sont envoyés. |
| AbsorbRouterAlert | -1744830459 | Cette valeur est égale à la constante Winsock 2 'SIO_ABSORB_RTRALERT'. |
| UnicastInterface | -1744830458 | Définissez l'interface utilisée pour les paquets unicast sortants. |
| LimitBroadcasts | -1744830457 | Cette valeur est égale à la constante Winsock 2 'SIO_LIMIT_BROADCASTS'. |
| BindToInterface | -1744830456 | Liez le socket à un indice d'interface spécifié. |
| MulticastInterface | -1744830455 | Définissez l'interface utilisée pour les paquets multicast sortants. |
| AddMulticastGroupOnInterface | -1744830454 | Rejoignez un groupe multicast en utilisant une interface identifiée par son indice. |
| DeleteMulticastGroupFromInterface | -1744830453 | Supprimez le socket d'un groupe multicast. |

## Voir aussi

* Namespace [System::Net::Sockets](../)
* Library [Aspose.Font for C++](../../)
