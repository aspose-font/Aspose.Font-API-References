---
title: "Classe TransformationMatrix"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.TransformationMatrix classe. Rappresenta una matrice di trasformazione 3x3  A B 0   C D 0   TX TY 1 . Trasforma le coordinate nel seguente modo x1  Ax  Cy  TX y1  Bx  Dy  TY"
type: docs
weight: 850
url: /it/net/aspose.font/transformationmatrix/
---
## TransformationMatrix class

Rappresenta la matrice di trasformazione 3x3 &#x7C; A B 0 &#x7C; &#x7C; C D 0 &#x7C; &#x7C; TX TY 1 &#x7C;. Trasforma le coordinate nel seguente modo: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY.

```csharp
public class TransformationMatrix : ICloneable
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [TransformationMatrix](transformationmatrix/#constructor)() | Crea una matrice di trasformazione standard 1 a 1: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]. |
| [TransformationMatrix](transformationmatrix/#constructor_2)(double[]) | Accetta una matrice di trasformazione con la seguente rappresentazione di array: [ A B C D TX TY ]. |
| [TransformationMatrix](transformationmatrix/#constructor_1)(double, double, double, double, double, double) | Crea una matrice di trasformazione [ A B C D TX TY ] |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [A](../../aspose.font/transformationmatrix/a/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione A. |
| [B](../../aspose.font/transformationmatrix/b/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione B. |
| [C](../../aspose.font/transformationmatrix/c/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione C. |
| [D](../../aspose.font/transformationmatrix/d/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione D. |
| [Item](../../aspose.font/transformationmatrix/item/) { get; } | Fornisce l'accesso all'array sottostante. |
| [TX](../../aspose.font/transformationmatrix/tx/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione TX. |
| [TY](../../aspose.font/transformationmatrix/ty/) { get; set; } | Ottiene o imposta il valore della matrice di trasformazione TY. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [Multiply](../../aspose.font/transformationmatrix/multiply/)(TransformationMatrix) | Moltiplica con un'altra matrice di trasformazione. Non modifica la matrice di trasformazione originale, restituisce un nuovo oggetto TransformationMatrix. |
| [Scale](../../aspose.font/transformationmatrix/scale/)(double, double, out double, out double) | Scala x e y con la matrice di trasformazione: x1 = A*x + C*y; y1 = B*x + D*y. |
| [ToArray](../../aspose.font/transformationmatrix/toarray/)() | Alloca un nuovo array, copia la matrice di trasformazione e lo restituisce. |
| [Transform](../../aspose.font/transformationmatrix/transform/)(double, double, out double, out double) | Trasforma x e y con la matrice di trasformazione: x1 = A*x + C*y + TX; y1 = B*x + D*y + TY. |
| [UnScale](../../aspose.font/transformationmatrix/unscale/)(double, double, out double, out double) | Scala indietro x1 e y1 e restituisce x e y prima della matrice di trasformazione. |
| [UnTransform](../../aspose.font/transformationmatrix/untransform/)(double, double, out double, out double) | Trasforma indietro x1 e y1 e restituisce x e y prima della matrice di trasformazione. |

### Vedi anche

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


