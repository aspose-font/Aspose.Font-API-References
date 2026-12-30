---
title: "Clase System::Threading::ManualResetEventSlim"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font para C++"
description: "Clase System::Threading::ManualResetEventSlim. Un evento manual de reinicio ligero que gira brevemente antes de recurrir a la espera del kernel. Los objetos de esta clase solo deben asignarse mediante System::MakeObject(). Nunca cree instancias en la pila o mediante el operador new en C++."
type: docs
weight: 1000
url: /es/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Un evento manual de reinicio ligero que gira brevemente antes de recurrir a la espera del kernel. Los objetos de esta clase solo deben asignarse mediante [System::MakeObject()](../../system/makeobject/). Nunca cree instancias en la pila o mediante el operador new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Verdadero si está actualmente señalizado. |
| [get_SpinCount](./get_spincount/)() const | Recuento de giros usado antes de recurrir a la espera del kernel. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Constructor predeterminado: inicialmente no señalizado, recuento de giros predeterminado. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Restablece el estado a no señalizado. |
| [Set](./set/)() | Establece el estado a señalizado y libera a todos los esperadores. |
| [Wait](./wait/)(int) | Bloquea hasta que se señalice o expire el tiempo de espera. |
| [Wait](./wait/)() | Bloquea indefinidamente hasta que se señalice. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
