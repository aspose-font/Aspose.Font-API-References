---
title: "TransformationMatrix"
second_title: "Справочник API Aspose.Font для Java"
description: "Представляет 3x3 матрицу  A   B   0   C   D   0   TX  TY  1 ."
type: docs
weight: 86
url: /ru/java/com.aspose.font/transformationmatrix/
---
**Inheritance:**
java.lang.Object
```
public class TransformationMatrix
```

Представляет 3x3 матрицу | A B 0 | | C D 0 | | TX TY 1 |. Преобразует координаты следующим образом: x1 = A\*x + C\*y + TX y1 = B\*x + D\*y + TY.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TransformationMatrix()](#TransformationMatrix--) | Создаёт стандартную единичную матрицу: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0] |
| [TransformationMatrix(double[] matrixArray)](#TransformationMatrix-double---) | Принимает матрицу преобразования со следующим представлением массива: [ A B C D TX TY ] |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Обеспечивает доступ к базовому массиву. |
| [getA()](#getA--) | Получает значение A матрицы преобразования. |
| [getB()](#getB--) | Получает значение B матрицы преобразования. |
| [getC()](#getC--) | Получает значение C матрицы преобразования. |
| [getClass()](#getClass--) |  |
| [getD()](#getD--) | Получает значение D матрицы преобразования. |
| [getTX()](#getTX--) | Получает значение TX матрицы преобразования. |
| [getTY()](#getTY--) | Получает значение матрицы трансформации TY. |
| [hashCode()](#hashCode--) |  |
| [multiply(TransformationMatrix matrix)](#multiply-com.aspose.font.TransformationMatrix-) | Умножает на другую матрицу трансформации. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [scale(double x, double y, double[] x1, double[] y1)](#scale-double-double-double---double---) | Масштабирует x и y с помощью матрицы трансформации: x1 = A\*x + C\*y; y1 = B\*x + D\*y. |
| [setA(double value)](#setA-double-) | Устанавливает значение матрицы трансформации A. |
| [setB(double value)](#setB-double-) | Устанавливает значение матрицы трансформации B. |
| [setC(double value)](#setC-double-) | Устанавливает значение матрицы трансформации C. |
| [setD(double value)](#setD-double-) | Устанавливает значение матрицы трансформации D. |
| [setTX(double value)](#setTX-double-) | Устанавливает значение матрицы трансформации TX. |
| [setTY(double value)](#setTY-double-) | Устанавливает значение матрицы трансформации TY. |
| [toArray()](#toArray--) | Выделяет новый массив, копирует матрицу трансформации и возвращает его. |
| [toString()](#toString--) |  |
| [transform(double x, double y, double[] x1, double[] y1)](#transform-double-double-double---double---) | Трансформирует x и y с помощью матрицы трансформации: x1 = A\*x + C\*y + TX; y1 = B\*x + D\*y + TY. |
| [unScale(double x1, double y1, double[] x, double[] y)](#unScale-double-double-double---double---) | Обратно масштабирует x1 и y1 и возвращает x и y до применения матрицы трансформации. |
| [unTransform(double x1, double y1, double[] x, double[] y)](#unTransform-double-double-double---double---) | Обратно трансформирует x1 и y1 и возвращает x и y до применения матрицы трансформации. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TransformationMatrix() {#TransformationMatrix--}
```
public TransformationMatrix()
```


Создаёт стандартную единичную матрицу: [ A B C D TX TY ] = [ 1, 0, 0, 1, 0, 0]

### TransformationMatrix(double[] matrixArray) {#TransformationMatrix-double---}
```
public TransformationMatrix(double[] matrixArray)
```


Принимает матрицу преобразования со следующим представлением массива: [ A B C D TX TY ]

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| matrixArray | double[] | Массив со значениями матрицы трансформации, должен содержать 6 элементов. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### get(int index) {#get-int-}
```
public double get(int index)
```


Обеспечивает доступ к базовому массиву.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| индекс | int | Индекс в массиве матрицы трансформации. |

**Returns:**
double - Элемент базового массива по индексу.
### getA() {#getA--}
```
public double getA()
```


Получает значение A матрицы преобразования.

**Returns:**
double - Значение матрицы трансформации A.
### getB() {#getB--}
```
public double getB()
```


Получает значение B матрицы преобразования.

**Returns:**
double - Значение матрицы трансформации B.
### getC() {#getC--}
```
public double getC()
```


Получает значение C матрицы преобразования.

**Returns:**
double - Значение матрицы трансформации C.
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


Получает значение D матрицы преобразования.

**Returns:**
double - Значение матрицы трансформации D.
### getTX() {#getTX--}
```
public double getTX()
```


Получает значение TX матрицы преобразования.

**Returns:**
double - Значение матрицы трансформации TX.
### getTY() {#getTY--}
```
public double getTY()
```


Получает значение матрицы трансформации TY.

**Returns:**
double - Значение матрицы трансформации TY.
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


Умножает на другую матрицу трансформации. Не изменяет оригинальную матрицу трансформации, возвращает новый объект TransformationMatrix.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| matrix | [TransformationMatrix](../../com.aspose.font/transformationmatrix) | Матрица преобразования для умножения. |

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


Масштабирует x и y с помощью матрицы трансформации: x1 = A\*x + C\*y; y1 = B\*x + D\*y.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| x | double | Исходная координата x |
| y | double | Исходная координата y. |
| x1 | double[] | Координата x масштабирована. |
| y1 | double[] | Координата y масштабирована. |

### setA(double value) {#setA-double-}
```
public void setA(double value)
```


Устанавливает значение матрицы трансформации A.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования A. |

### setB(double value) {#setB-double-}
```
public void setB(double value)
```


Устанавливает значение матрицы трансформации B.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования B. |

### setC(double value) {#setC-double-}
```
public void setC(double value)
```


Устанавливает значение матрицы трансформации C.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования C. |

### setD(double value) {#setD-double-}
```
public void setD(double value)
```


Устанавливает значение матрицы трансформации D.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования D. |

### setTX(double value) {#setTX-double-}
```
public void setTX(double value)
```


Устанавливает значение матрицы трансформации TX.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования TX. |

### setTY(double value) {#setTY-double-}
```
public void setTY(double value)
```


Устанавливает значение матрицы трансформации TY.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | double | Значение матрицы преобразования TY. |

### toArray() {#toArray--}
```
public double[] toArray()
```


Выделяет новый массив, копирует матрицу трансформации и возвращает его.

**Returns:**
double[] — TransformationMatrix в виде массива.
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


Трансформирует x и y с помощью матрицы трансформации: x1 = A\*x + C\*y + TX; y1 = B\*x + D\*y + TY.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| x | double | Исходная координата x. |
| y | double | Исходная координата y. |
| x1 | double[] | Преобразованная координата x. |
| y1 | double[] | Преобразованная координата y. |

### unScale(double x1, double y1, double[] x, double[] y) {#unScale-double-double-double---double---}
```
public void unScale(double x1, double y1, double[] x, double[] y)
```


Обратно масштабирует x1 и y1 и возвращает x и y до применения матрицы трансформации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| x1 | double | Координата x1 |
| y1 | double | Координата y1 |
| x | double[] | Координата x возвращена к исходному масштабу. |
| y | double[] | Координата y возвращена к исходному масштабу. |

### unTransform(double x1, double y1, double[] x, double[] y) {#unTransform-double-double-double---double---}
```
public void unTransform(double x1, double y1, double[] x, double[] y)
```


Обратно трансформирует x1 и y1 и возвращает x и y до применения матрицы трансформации.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| x1 | double | Координата x1. |
| y1 | double | Координата y1. |
| x | double[] | Координата x преобразована обратно. |
| y | double[] | Координата y преобразована обратно. |

### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

