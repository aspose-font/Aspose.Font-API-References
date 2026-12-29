---
title: "CurveTo"
second_title: "Aspose.Font Java için API Referansı"
description: "CurveTo işlemini temsil eder."
type: docs
weight: 30
url: /tr/java/com.aspose.font/curveto/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IPathSegment](../../com.aspose.font/ipathsegment)
```
public class CurveTo implements IPathSegment
```

CurveTo işlemini temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [clone()](#clone--) | Mevcut örneğin bir kopyası olan yeni bir nesne oluşturur. |
| [copy()](#copy--) | Segment nesnesinin bir kopyasını oluşturur. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getX1()](#getX1--) | x1 koordinatını alır. |
| [getX2()](#getX2--) | x2 koordinatını alır. |
| [getX3()](#getX3--) | x3 koordinatını alır. |
| [getY1()](#getY1--) | y1 koordinatını alır. |
| [getY2()](#getY2--) | y2 koordinatını alır. |
| [getY3()](#getY3--) | y3 koordinatını alır. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [shift(double dx, double dy)](#shift-double-double-) | x ve y koordinatlarıyla kaydırma yapar. |
| [toString()](#toString--) |  |
| [transform(TransformationMatrix matrix)](#transform-com.aspose.font.TransformationMatrix-) | Koordinatları dönüşüm matrisiyle dönüştürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### clone() {#clone--}
```
public Object clone()
```


Mevcut örneğin bir kopyası olan yeni bir nesne oluşturur.

**Returns:**
java.lang.Object - Bu örneğin bir kopyası olan yeni bir nesne.
### copy() {#copy--}
```
public IPathSegment copy()
```


Segment nesnesinin bir kopyasını oluşturur.

**Returns:**
[IPathSegment](../../com.aspose.font/ipathsegment) - Copy of the segment object.
### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getX1() {#getX1--}
```
public double getX1()
```


x1 koordinatını alır.

**Returns:**
double - Koordinat x1.
### getX2() {#getX2--}
```
public double getX2()
```


x2 koordinatını alır.

**Returns:**
double - Koordinat x2.
### getX3() {#getX3--}
```
public double getX3()
```


x3 koordinatını alır.

**Returns:**
double - Koordinat x3.
### getY1() {#getY1--}
```
public double getY1()
```


y1 koordinatını alır.

**Returns:**
double - Koordinat y1.
### getY2() {#getY2--}
```
public double getY2()
```


y2 koordinatını alır.

**Returns:**
double - Koordinat y2.
### getY3() {#getY3--}
```
public double getY3()
```


y3 koordinatını alır.

**Returns:**
double - Koordinat y3.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### shift(double dx, double dy) {#shift-double-double-}
```
public void shift(double dx, double dy)
```


x ve y koordinatlarıyla kaydırma yapar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| dx | double | dx değeri. |
| dy | double | dy değeri. |

### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### transform(TransformationMatrix matrix) {#transform-com.aspose.font.TransformationMatrix-}
```
public void transform(TransformationMatrix matrix)
```


Koordinatları dönüşüm matrisiyle dönüştürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| matrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Dönüşüm matrisi. |

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

