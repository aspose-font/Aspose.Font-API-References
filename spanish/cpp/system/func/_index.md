---
title: "Clase System::Func"
linktitle: "Func"
second_title: "Aspose.Font para C++"
description: "Clase System::Func. Delegado de función. Este tipo debe ser asignado en la pila y pasado a funciones por valor o por referencia. Nunca use la clase System::SmartPtr para gestionar objetos de este tipo en C++."
type: docs
weight: 3000
url: /es/cpp/system/func/
---
## Func class


Delegado de función. Este tipo debe ser asignado en la pila y pasado a funciones por valor o por referencia. Nunca use la clase [System::SmartPtr](../smartptr/) para gestionar objetos de este tipo.

```cpp
template<typename...>class Func : public System::MulticastDelegate<::System::Detail::FuncArgsReorderer<void(), Args...>::type>
```


| Parámetro | Descripción |
| --- | --- |
| Args | Argumentos de llamada, luego tipo de retorno obligatorio. |
## Métodos

| Método | Descripción |
| --- | --- |
| [Func](./func/)() | Constructor predeterminado que crea un Func nulo. |
| [Func](./func/)(T\&&) | Constructor que crea el objeto [Func](./) y le asigna un valor (ya sea una devolución de llamada real o nullptr). |
| [Func](./func/)(const Func\&) | Constructor de copia. |
| [Func](./func/)(Func\&&) | Constructor de movimiento. |
| [operator=](./operator=/)(const Func\&) | Asignación por copia. |
| [operator=](./operator=/)(Func\&&) | Asignación por movimiento. |
| [~Func](./~func/)() | Destructor. |
## Observaciones



```cpp
#include "system/func.h"
#include <iostream>

// Esta función acepta una instancia del delegado System::Func como parámetro.
void Print(int x, const System::Func<int, int> &func)
{
  std::cout << func(x) << std::endl;
}

int main()
{
  // Cree una instancia del delegado System::Func.
  auto func = static_cast<System::Func<int, int>>([](int x) -> int
  {
    return x * x;
  });

  // Pase la instancia creada como argumento de función.
  Print(1, func);
  Print(2, func);
  Print(3, func);

  return 0;
}
/*
This code example produces the following output:
1
4
9
*/
```

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
