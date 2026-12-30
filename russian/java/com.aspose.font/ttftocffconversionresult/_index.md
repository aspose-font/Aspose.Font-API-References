---
title: "TtfToCffConversionResult"
second_title: "Справочник API Aspose.Font для Java"
description: "Представляет результат конвертации TrueType‑шрифта в формат CFF."
type: docs
weight: 122
url: /ru/java/com.aspose.font/ttftocffconversionresult/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontConversionResult](../../com.aspose.font/fontconversionresult)
```
public class TtfToCffConversionResult extends FontConversionResult
```

Представляет результат конвертации TrueType‑шрифта в формат CFF.

Содержит преобразованный шрифт CFF и дополнительную информацию, специфичную для преобразования TrueType в CFF.
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCodeToCidMap()](#getCodeToCidMap--) | Получает сопоставление между кодами символов исходного шрифта TrueType и CID преобразованного шрифта CFF с CID‑ключом. |
| [getFont()](#getFont--) | Получает шрифт, полученный в результате операции преобразования. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCodeToCidMap() {#getCodeToCidMap--}
```
public Map<Long,Long> getCodeToCidMap()
```


Получает сопоставление между кодами символов исходного шрифта TrueType и CID преобразованного шрифта CFF с CID‑ключом.

Сопоставление доступно, когда шрифт преобразуется в шрифт CFF с CID‑ключом.

**Returns:**
java.util.Map<java.lang.Long,java.lang.Long>
### getFont() {#getFont--}
```
public Font getFont()
```


Получает шрифт, полученный в результате операции преобразования.

**Returns:**
[Font](../../com.aspose.font/font)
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




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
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

