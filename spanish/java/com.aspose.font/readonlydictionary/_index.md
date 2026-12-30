---
title: "ReadOnlyDictionary"
second_title: "Referencia de API de Aspose.Font para Java"
description: 
type: docs
weight: 79
url: /es/java/com.aspose.font/readonlydictionary/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.Collections.Generic.IGenericDictionary
```
public final class ReadOnlyDictionary<TKey,TValue> implements System.Collections.Generic.IGenericDictionary<TKey,TValue>
```
## Constructores

| Constructor | Descripción |
| --- | --- |
| [ReadOnlyDictionary(System.Collections.Generic.IGenericDictionary<TKey,TValue> dictionary)](#ReadOnlyDictionary-com.aspose.ms.System.Collections.Generic.IGenericDictionary-TKey-TValue--) |  |
## Métodos

| Método | Descripción |
| --- | --- |
| [addItem(TKey key, TValue value)](#addItem-TKey-TValue-) |  |
| [addItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)](#addItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--) |  |
| [clear()](#clear--) |  |
| [containsItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)](#containsItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--) |  |
| [containsKey(TKey key)](#containsKey-TKey-) |  |
| [copyToTArray(System.Collections.Generic.KeyValuePair<TKey,TValue>[] array, int arrayIndex)](#copyToTArray-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue----int-) |  |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getKeys()](#getKeys--) |  |
| [getValues()](#getValues--) |  |
| [get_Item(TKey key)](#get-Item-TKey-) |  |
| [hashCode()](#hashCode--) |  |
| [isReadOnly()](#isReadOnly--) |  |
| [iterator()](#iterator--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)](#removeItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--) |  |
| [removeItemByKey(TKey key)](#removeItemByKey-TKey-) |  |
| [set_Item(TKey key, TValue value)](#set-Item-TKey-TValue-) |  |
| [size()](#size--) |  |
| [toString()](#toString--) |  |
| [tryGetValue(TKey key, Object[] value)](#tryGetValue-TKey-java.lang.Object---) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### ReadOnlyDictionary(System.Collections.Generic.IGenericDictionary<TKey,TValue> dictionary) {#ReadOnlyDictionary-com.aspose.ms.System.Collections.Generic.IGenericDictionary-TKey-TValue--}
```
public ReadOnlyDictionary(System.Collections.Generic.IGenericDictionary<TKey,TValue> dictionary)
```


**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| diccionario | com.aspose.ms.System.Collections.Generic.IGenericDictionary<TKey,TValue> |  |

### addItem(TKey key, TValue value) {#addItem-TKey-TValue-}
```
public void addItem(TKey key, TValue value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |
| valor | TValue |  |

### addItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item) {#addItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--}
```
public void addItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| elemento | com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> |  |

### clear() {#clear--}
```
public void clear()
```




### containsItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item) {#containsItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--}
```
public boolean containsItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| elemento | com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> |  |

**Returns:**
boolean
### containsKey(TKey key) {#containsKey-TKey-}
```
public boolean containsKey(TKey key)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |

**Returns:**
boolean
### copyToTArray(System.Collections.Generic.KeyValuePair<TKey,TValue>[] array, int arrayIndex) {#copyToTArray-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue----int-}
```
public void copyToTArray(System.Collections.Generic.KeyValuePair<TKey,TValue>[] array, int arrayIndex)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| matriz | com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue>[] |  |
| arrayIndex | int |  |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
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
### getKeys() {#getKeys--}
```
public System.Collections.Generic.IGenericCollection<TKey> getKeys()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericCollection<TKey>
### getValues() {#getValues--}
```
public System.Collections.Generic.IGenericCollection<TValue> getValues()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericCollection<TValue>
### get_Item(TKey key) {#get-Item-TKey-}
```
public TValue get_Item(TKey key)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |

**Returns:**
TValue
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isReadOnly() {#isReadOnly--}
```
public boolean isReadOnly()
```




**Returns:**
boolean
### iterator() {#iterator--}
```
public System.Collections.Generic.IGenericEnumerator<System.Collections.Generic.KeyValuePair<TKey,TValue>> iterator()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerator<com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue>>
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### removeItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item) {#removeItem-com.aspose.ms.System.Collections.Generic.KeyValuePair-TKey-TValue--}
```
public boolean removeItem(System.Collections.Generic.KeyValuePair<TKey,TValue> item)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| elemento | com.aspose.ms.System.Collections.Generic.KeyValuePair<TKey,TValue> |  |

**Returns:**
boolean
### removeItemByKey(TKey key) {#removeItemByKey-TKey-}
```
public boolean removeItemByKey(TKey key)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |

**Returns:**
boolean
### set_Item(TKey key, TValue value) {#set-Item-TKey-TValue-}
```
public void set_Item(TKey key, TValue value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |
| valor | TValue |  |

### size() {#size--}
```
public int size()
```




**Returns:**
int
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### tryGetValue(TKey key, Object[] value) {#tryGetValue-TKey-java.lang.Object---}
```
public boolean tryGetValue(TKey key, Object[] value)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| clave | TKey |  |
| valor | java.lang.Object[] |  |

**Returns:**
boolean
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

