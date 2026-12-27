---
title: "System::Net::NetworkCredential class"
linktitle: "NetworkCredential"
second_title: "Aspose.Font para C++"
description: "System::Net::NetworkCredential class. Proporciona credenciales para los esquemas de autenticación basados en contraseña. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject() function. Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 3000
url: /es/cpp/system.net/networkcredential/
---
## NetworkCredential class


Proporciona credenciales para los esquemas de autenticación basados en contraseña. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/) . Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallos de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
class NetworkCredential : public System::Net::ICredentials,
                          public System::Net::ICredentialsByHost,
                          public virtual System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_Domain](./get_domain/)() | Obtiene el dominio que verifica las credenciales. |
| [get_Password](./get_password/)() | Obtiene la contraseña. |
| [get_UserName](./get_username/)() | Información RTTI. |
| [GetCredential](./getcredential/)(System::SharedPtr\<Uri\>, String) override | Devuelve credenciales para la URI especificada y el tipo de autenticación. |
| [GetCredential](./getcredential/)(String, int32_t, String) override | Devuelve credenciales para el nombre de host, puerto y tipo de autenticación especificados. |
| [NetworkCredential](./networkcredential/)() | Construye una nueva instancia. |
| [NetworkCredential](./networkcredential/)(String, String) | Construye una nueva instancia. |
| [NetworkCredential](./networkcredential/)(String, String, String) | Construye una nueva instancia. |
| [set_Domain](./set_domain/)(String) | Establece el dominio que verifica las credenciales. |
| [set_Password](./set_password/)(String) | Establece la contraseña. |
| [set_UserName](./set_username/)(String) | Establece el nombre de usuario. |
## Ver también

* Class [ICredentials](../icredentials/)
* Class [ICredentialsByHost](../icredentialsbyhost/)
* Class [Object](../../system/object/)
* Namespace [System::Net](../)
* Library [Aspose.Font for C++](../../)
