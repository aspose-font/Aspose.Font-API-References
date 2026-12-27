---
title: "Método System::Threading::Thread::Join"
linktitle: "Join"
second_title: "Aspose.Font para C++"
description: "Método System::Threading::Thread::Join. Une el hilo administrado. Realiza una espera ilimitada si es necesario en C++."
type: docs
weight: 1400
url: /es/cpp/system.threading/thread/join/
---
## Thread::Join() method


Se une al hilo administrado. Realiza una espera ilimitada si es necesario.

```cpp
void System::Threading::Thread::Join()
```

## Ver también

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Thread::Join(int) method


Se une al hilo administrado. Realiza una espera limitada.

```cpp
bool System::Threading::Thread::Join(int millisecondsTimeout)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| millisecondsTimeout | int | Tiempo de espera en milisegundos. |

### ReturnValue

Verdadero si el hilo se unió correctamente, falso si se excedió el tiempo de espera.

## Ver también

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Thread::Join(TimeSpan) method


Se une al hilo administrado. Realiza una espera limitada.

```cpp
bool System::Threading::Thread::Join(TimeSpan timeout)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| timeout | TimeSpan | Un [Intervalo de tiempo](../../../system/timespan/) establecido a la cantidad de tiempo para esperar a que el hilo termine. |

### ReturnValue

Verdadero si el hilo se unió correctamente, falso si se excedió el tiempo de espera.

## Ver también

* Class [TimeSpan](../../../system/timespan/)
* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
