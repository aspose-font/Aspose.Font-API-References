---
title: "Font.Convert"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode Font. Convertit la police en un autre format"
type: docs
weight: 160
url: /fr/net/aspose.font/font/convert/
---
## Convert(FontType) {#convert_1}

Convertit la Font en un autre format.

```csharp
public abstract Font Convert(FontType fontType)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | Type de format de police dans lequel convertir. |

### Valeur de retour

Police convertie dans le nouveau format.

## Remarques

Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

### Voir aussi

* enum [FontType](../../fonttype/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Convertit la font en un autre format en utilisant les options de conversion spécifiées.

```csharp
public virtual FontConversionResult Convert(FontType fontType, ConversionOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | Type de format de police dans lequel convertir. |
| options | ConversionOptions | Options qui contrôlent le processus de conversion. |

### Valeur de retour

Un résultat de conversion contenant la police convertie et des informations supplémentaires spécifiques à la conversion, si disponibles.

## Remarques

Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

### Voir aussi

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [Font](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


