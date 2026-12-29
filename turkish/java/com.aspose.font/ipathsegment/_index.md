---
title: "IPathSegment"
second_title: "Aspose.Font Java için API Referansı"
description: "Herhangi bir yol segmentinin arayüzünü temsil eder."
type: docs
weight: 142
url: /tr/java/com.aspose.font/ipathsegment/
---
**All Implemented Interfaces:**
java.lang.Cloneable
```
public interface IPathSegment extends Cloneable
```

Herhangi bir yol segmentinin arayüzünü temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [copy()](#copy--) | Segment nesnesinin bir kopyasını oluşturur. |
| [shift(double dx, double dy)](#shift-double-double-) | x ve y koordinatlarıyla kaydırma yapar. |
| [transform(TransformationMatrix matrix)](#transform-com.aspose.font.TransformationMatrix-) | Koordinatları dönüşüm matrisiyle dönüştürür. |
### copy() {#copy--}
```
public abstract IPathSegment copy()
```


Segment nesnesinin bir kopyasını oluşturur.

**Returns:**
[IPathSegment](../../com.aspose.font/ipathsegment) - Copy of the segment object.
### shift(double dx, double dy) {#shift-double-double-}
```
public abstract void shift(double dx, double dy)
```


x ve y koordinatlarıyla kaydırma yapar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dx | double | dx değeri. |
| dy | double | dy değeri. |

### transform(TransformationMatrix matrix) {#transform-com.aspose.font.TransformationMatrix-}
```
public abstract void transform(TransformationMatrix matrix)
```


Koordinatları dönüşüm matrisiyle dönüştürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| matrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Dönüşüm matrisi. |

