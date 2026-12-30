---
title: "TtfFont.Convert"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfFont. Convertit la police en un autre format"
type: docs
weight: 160
url: /fr/net/aspose.font.ttf/ttffont/convert/
---
## Convert(FontType) {#convert_2}

Convertit la Font en un autre format.

```csharp
public override Font Convert(FontType fontType)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | Type de format de police dans lequel convertir. |

### Valeur de retour

Police convertie dans le nouveau format.

## Remarques

Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

### Voir aussi

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ConversionOptions) {#convert}

Convertit la font en un autre format en utilisant les options de conversion spécifiées.

```csharp
public override FontConversionResult Convert(FontType fontType, ConversionOptions options)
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
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;) {#convert_3}

Convertit la Font en un autre format avec un jeu de caractères limité

```csharp
public Font Convert(FontType fontType, ICollection<uint> limitingCharacterSet)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | Type de format de police dans lequel convertir. |
| limitingCharacterSet | ICollection`1 | Une collection de codes de caractères qui détermine quels glyphes sont inclus dans la police résultante. Passez null pour convertir la police sans restreindre l'ensemble des glyphes. |

### Valeur de retour

Police convertie dans le nouveau format.

## Remarques

Remarque : les types de police TTF et CFF ne sont désormais pris en charge que.

### Voir aussi

* class [Font](../../../aspose.font/font/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## Convert(FontType, ICollection&lt;uint&gt;, ConversionOptions) {#convert_1}

Convertit la font en un autre format avec un jeu de caractères limité en utilisant les options de conversion spécifiées.

```csharp
public FontConversionResult Convert(FontType fontType, ICollection<uint> limitingCharacterSet, 
    ConversionOptions options)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| fontType | FontType | Type de format de police dans lequel convertir. |
| limitingCharacterSet | ICollection`1 | Une collection de codes de caractères qui détermine quels glyphes sont inclus dans la police résultante. Passez null pour convertir la police sans restreindre l'ensemble des glyphes. |
| options | ConversionOptions | Options qui contrôlent le processus de conversion. |

### Valeur de retour

Un résultat de conversion contenant la police convertie et des informations supplémentaires spécifiques à la conversion, si disponibles

### Voir aussi

* class [FontConversionResult](../../../aspose.font.conversion/fontconversionresult/)
* enum [FontType](../../../aspose.font/fonttype/)
* class [ConversionOptions](../../../aspose.font.conversion/conversionoptions/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


