---
title: "Aspose::Font::AssemblyConstants clase"
linktitle: "AssemblyConstants"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::AssemblyConstants clase. Define las constantes que participan en la comprobación de licencia del componente. Estas solían definirse directamente como atributos de ensamblado, pero las trasladé a una clase separada porque en .NET Compact Framework no puedo acceder a los atributos de ensamblado. Ahora el código de licenciamiento, cuando se compila para .NET Compact Framework, utiliza estas constantes en lugar de los atributos de ensamblado en C++."
type: docs
weight: 100
url: /es/cpp/aspose.font/assemblyconstants/
---
## AssemblyConstants class


Define las constantes que participan en la verificación de licencia del componente. Estas solían definirse directamente como atributos de ensamblado, pero las trasladé a una clase separada porque en .NET Compact Framework no puedo acceder a los atributos de ensamblado. Ahora el código de licenciamiento, cuando se compila para .NET Compact Framework, utiliza estas constantes en lugar de los atributos de ensamblado.

```cpp
class AssemblyConstants
```

## Métodos

| Método | Descripción |
| --- | --- |
| [AssemblyConstants](./assemblyconstants/)() |  |
## Campos

| Campo | Descripción |
| --- | --- |
| static [Family](./family/) |  |
| static [Platform](./platform/) |  |
| static [Product](./product/) | Esto se usa en el código de licenciamiento de **Aspose** para verificar que la licencia es para el producto correcto. |
| static [ReleaseDate](./releasedate/) | Esto se usa en el código de licenciamiento de **Aspose** para comprobar la expiración de la suscripción. Necesitas establecer esto a la fecha en que publicas una versión o una corrección. |
| static [Title](./title/) |  |
| static [Version](./version/) | La versión del ensamblado. |
## Ver también

* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
