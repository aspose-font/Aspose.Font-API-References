---
title: "DönüşümMatrisi"
second_title: "Aspose.Font Java için API Referansı"
description: "3x3 matrisini temsil eder  A   B   0   C   D   0   TX  TY  1 ."
type: docs
weight: 86
url: /tr/java/com.aspose.font/transformationmatrix/
---
**Inheritance:**
java.lang.Object
```
public class TransformationMatrix
```

3x3 matrisini temsil eder | A B 0 | | C D 0 | | TX TY 1 |. Koordinatları aşağıdaki şekilde dönüştürür: x1 = A\*x + C\*y + TX y1 = B\*x + D\*y + TY.
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [TransformationMatrix()](#TransformationMatrix--) | Standart 1'e 1 matrisini oluşturur: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0] |
| [TransformationMatrix(double[] matrixArray)](#TransformationMatrix-double---) | Aşağıdaki dizi temsiliyle bir dönüşüm matrisini kabul eder: [ A B C D TX TY ] |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Temel diziye erişim sağlar. |
| [getA()](#getA--) | A dönüşüm matrisi değerini alır. |
| [getB()](#getB--) | B dönüşüm matrisi değerini alır. |
| [getC()](#getC--) | C dönüşüm matrisi değerini alır. |
| [getClass()](#getClass--) |  |
| [getD()](#getD--) | D dönüşüm matrisi değerini alır. |
| [getTX()](#getTX--) | TX dönüşüm matrisi değerini alır. |
| [getTY()](#getTY--) | TY dönüşüm matrisi değerini alır. |
| [hashCode()](#hashCode--) |  |
| [multiply(TransformationMatrix matrix)](#multiply-com.aspose.font.TransformationMatrix-) | Başka bir dönüşüm matrisiyle çarpar. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [scale(double x, double y, double[] x1, double[] y1)](#scale-double-double-double---double---) | Dönüşüm matrisiyle x ve y'yi ölçeklendirir: x1 = A\*x + C\*y; y1 = B\*x + D\*y. |
| [setA(double value)](#setA-double-) | A dönüşüm matrisi değerini ayarlar. |
| [setB(double value)](#setB-double-) | B dönüşüm matrisi değerini ayarlar. |
| [setC(double value)](#setC-double-) | C dönüşüm matrisi değerini ayarlar. |
| [setD(double value)](#setD-double-) | D dönüşüm matrisi değerini ayarlar. |
| [setTX(double value)](#setTX-double-) | TX dönüşüm matrisi değerini ayarlar. |
| [setTY(double value)](#setTY-double-) | TY dönüşüm matrisi değerini ayarlar. |
| [toArray()](#toArray--) | Yeni bir dizi ayırır, dönüşüm matrisini kopyalar ve döndürür. |
| [toString()](#toString--) |  |
| [transform(double x, double y, double[] x1, double[] y1)](#transform-double-double-double---double---) | Dönüşüm matrisiyle x ve y'yi dönüştürür: x1 = A\*x + C\*y + TX; y1 = B\*x + D\*y + TY. |
| [unScale(double x1, double y1, double[] x, double[] y)](#unScale-double-double-double---double---) | x1 ve y1'i geri ölçeklendirir ve dönüşüm matrisinden önceki x ve y'yi döndürür. |
| [unTransform(double x1, double y1, double[] x, double[] y)](#unTransform-double-double-double---double---) | x1 ve y1'i geri dönüştürür ve dönüşüm matrisinden önceki x ve y'yi döndürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TransformationMatrix() {#TransformationMatrix--}
```
public TransformationMatrix()
```


Standart 1'e 1 matrisini oluşturur: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]

### TransformationMatrix(double[] matrixArray) {#TransformationMatrix-double---}
```
public TransformationMatrix(double[] matrixArray)
```


Aşağıdaki dizi temsiliyle bir dönüşüm matrisini kabul eder: [ A B C D TX TY ]

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| matrixArray | double[] | Dönüşüm matrisi değerlerini içeren dizi, 6 öğeye sahip olmalıdır. |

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
### get(int index) {#get-int-}
```
public double get(int index)
```


Temel diziye erişim sağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| indeks | int | Dönüşüm matrisi dizisindeki indeks. |

**Returns:**
double - İndeksle temel dizinin öğesi.
### getA() {#getA--}
```
public double getA()
```


A dönüşüm matrisi değerini alır.

**Returns:**
double - Bir dönüşüm matrisi değeri.
### getB() {#getB--}
```
public double getB()
```


B dönüşüm matrisi değerini alır.

**Returns:**
double - B dönüşüm matrisi değeri.
### getC() {#getC--}
```
public double getC()
```


C dönüşüm matrisi değerini alır.

**Returns:**
double - C dönüşüm matrisi değeri.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getD() {#getD--}
```
public double getD()
```


D dönüşüm matrisi değerini alır.

**Returns:**
double - D dönüşüm matrisi değeri.
### getTX() {#getTX--}
```
public double getTX()
```


TX dönüşüm matrisi değerini alır.

**Returns:**
double - TX dönüşüm matrisi değeri.
### getTY() {#getTY--}
```
public double getTY()
```


TY dönüşüm matrisi değerini alır.

**Returns:**
double - TY dönüşüm matrisi değeri.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### multiply(TransformationMatrix matrix) {#multiply-com.aspose.font.TransformationMatrix-}
```
public TransformationMatrix multiply(TransformationMatrix matrix)
```


Başka bir dönüşüm matrisiyle çarpar. Orijinal dönüşüm matrisini değiştirmez, yeni bir TransformationMatrix nesnesi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| matrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Çarpılacak dönüşüm matrisi. |

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - New TransformationMatrix object.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### scale(double x, double y, double[] x1, double[] y1) {#scale-double-double-double---double---}
```
public void scale(double x, double y, double[] x1, double[] y1)
```


Dönüşüm matrisiyle x ve y'yi ölçeklendirir: x1 = A\*x + C\*y; y1 = B\*x + D\*y.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | double | Orijinal x koordinatı |
| y | double | Orijinal y koordinatı. |
| x1 | double[] | Ölçeklenmiş x koordinatı. |
| y1 | double[] | Ölçeklenmiş y koordinatı. |

### setA(double value) {#setA-double-}
```
public void setA(double value)
```


A dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | A dönüşüm matrisi değeri. |

### setB(double value) {#setB-double-}
```
public void setB(double value)
```


B dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | B dönüşüm matrisi değeri. |

### setC(double value) {#setC-double-}
```
public void setC(double value)
```


C dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | C dönüşüm matrisi değeri. |

### setD(double value) {#setD-double-}
```
public void setD(double value)
```


D dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | D dönüşüm matrisi değeri. |

### setTX(double value) {#setTX-double-}
```
public void setTX(double value)
```


TX dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | TX dönüşüm matrisi değeri. |

### setTY(double value) {#setTY-double-}
```
public void setTY(double value)
```


TY dönüşüm matrisi değerini ayarlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | double | TY dönüşüm matrisi değeri. |

### toArray() {#toArray--}
```
public double[] toArray()
```


Yeni bir dizi ayırır, dönüşüm matrisini kopyalar ve döndürür.

**Returns:**
double[] - Dizi biçiminde TransformationMatrix.
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### transform(double x, double y, double[] x1, double[] y1) {#transform-double-double-double---double---}
```
public void transform(double x, double y, double[] x1, double[] y1)
```


Dönüşüm matrisiyle x ve y'yi dönüştürür: x1 = A\*x + C\*y + TX; y1 = B\*x + D\*y + TY.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | double | Orijinal x koordinatı. |
| y | double | Orijinal y koordinatı. |
| x1 | double[] | Dönüştürülmüş x koordinatı. |
| y1 | double[] | Dönüştürülmüş y koordinatı. |

### unScale(double x1, double y1, double[] x, double[] y) {#unScale-double-double-double---double---}
```
public void unScale(double x1, double y1, double[] x, double[] y)
```


x1 ve y1'i geri ölçeklendirir ve dönüşüm matrisinden önceki x ve y'yi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x1 | double | Koordinat x1 |
| y1 | double | Koordinat y1 |
| x | double[] | Koordinat x geri ölçeklendi. |
| y | double[] | Koordinat y geri ölçeklendi. |

### unTransform(double x1, double y1, double[] x, double[] y) {#unTransform-double-double-double---double---}
```
public void unTransform(double x1, double y1, double[] x, double[] y)
```


x1 ve y1'i geri dönüştürür ve dönüşüm matrisinden önceki x ve y'yi döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x1 | double | Koordinat x1. |
| y1 | double | Koordinat y1. |
| x | double[] | Koordinat x geri dönüştürüldü. |
| y | double[] | Koordinat y geri dönüştürüldü. |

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

