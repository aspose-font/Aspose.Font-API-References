---
title: "Classe TransformationMatrix"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.TransformationMatrix classe. Représente une matrice de transformation 3x3  A B 0   C D 0   TX TY 1 . Transforme les coordonnées de la manière suivante x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /fr/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Représente une matrice de transformation 3x3 &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Transforme les coordonnées de la manière suivante : x1 = A*x + C*y + TX ; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Crée une matrice de transformation standard 1 à 1 : [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Accepte une matrice de transformation avec la représentation de tableau suivante : [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Crée la matrice de transformation [ A B C D TX TY ] |

## Propriétés

| Nom | Description |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation A. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation B. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation C. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation D. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Fournit l'accès au tableau sous-jacent. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation TX. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Obtient ou définit la valeur de la matrice de transformation TY. |

## Méthodes

| Nom | Description |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Multiplie avec une autre matrice de transformation. Ne modifie pas la matrice de transformation originale, renvoie un nouvel objet TransformationMatrix. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Mise à l'échelle de x et y avec la matrice de transformation : x1 = A*x + C*y ; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Alloue un nouveau tableau, copie la matrice de transformation et le renvoie. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Transforme x et y avec la matrice de transformation : x1 = A*x + C*y + TX ; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Ramène x1 et y1 à l'échelle inverse et renvoie x et y avant la matrice de transformation. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Transforme en sens inverse x1 et y1 et renvoie x et y avant la matrice de transformation. |

### Voir aussi

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


