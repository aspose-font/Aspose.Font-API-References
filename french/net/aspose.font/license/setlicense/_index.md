---
title: "License.SetLicense"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode License. Licence le composant."
type: docs
weight: 20
url: /fr/net/aspose.font/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Licence le composant.

```csharp
public void SetLicense(string licenseName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| licenseName | Chaîne | Peut être un nom de fichier complet ou court ou le nom d'une ressource intégrée. Utilisez une chaîne vide pour passer en mode d'évaluation. |

## Remarques

Essaye de trouver la licence aux emplacements suivants :

1. Chemin explicite.

2. Le dossier contenant l'assembly du composant Aspose.

3. Le dossier contenant l'assembly appelant du client.

4. Le dossier contenant l'assembly d'entrée (démarrage).

5. Une ressource intégrée dans l'assembly appelant du client.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Chemin explicite.

2. Une ressource intégrée dans l'assembly appelant du client.

2. Le dossier contenant le fichier JAR du composant Aspose.

3. Le dossier contenant le fichier JAR appelant du client.

### Voir aussi

* class [License](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## SetLicense(Stream) {#setlicense}

Licence le composant.

```csharp
public void SetLicense(Stream stream)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| stream | Stream | Un flux qui contient la licence. |

## Remarques

Utilisez cette méthode pour charger une licence à partir d'un flux.

### Voir aussi

* class [License](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


