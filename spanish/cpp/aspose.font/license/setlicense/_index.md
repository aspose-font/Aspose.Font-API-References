---
title: "Método Aspose::Font::License::SetLicense"
linktitle: "SetLicense"
second_title: "Aspose.Font para C++"
description: "Método Aspose::Font::License::SetLicense. Licencia el componente en C++."
type: docs
weight: 400
url: /es/cpp/aspose.font/license/setlicense/
---
## License::SetLicense(const System::SharedPtr\<System::IO::Stream\>\&) method


Licencia el componente.

```cpp
void Aspose::Font::License::SetLicense(const System::SharedPtr<System::IO::Stream> &stream)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| flujo | const System::SharedPtr\<System::IO::Stream\>\& | Un flujo que contiene la licencia. |
## Observaciones



Utilice este método para cargar una licencia desde un flujo.

<javaName>void setLicense(java.io.InputStream stream)</javaName>
## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Stream](../../../system.io/stream/)
* Class [License](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
## License::SetLicense(const System::String\&) method


Licencia el componente.

```cpp
void Aspose::Font::License::SetLicense(const System::String &licenseName)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| licenseName | const System::String\& | Puede ser un nombre de archivo completo o corto<ms> o el nombre de un recurso incrustado</ms>. Utilice una cadena vacía para cambiar al modo de evaluación. |
## Observaciones


Intenta encontrar la licencia en las siguientes ubicaciones:

1. Ruta explícita.

<ms>

2. La carpeta que contiene el ensamblado del componente **Aspose**.

3. La carpeta que contiene el ensamblado que llama el cliente.

4. La carpeta que contiene el ensamblado de entrada (inicio).

5. Un recurso incrustado en el ensamblado que llama el cliente.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Ruta explícita.

2. Un recurso incrustado en el ensamblado que llama el cliente.

</ms>

<java>

2. La carpeta que contiene el archivo JAR del componente **Aspose**.

3. La carpeta que contiene el archivo JAR que llama el cliente.

</java>

## Ver también

* Class [String](../../../system/string/)
* Class [License](../)
* Namespace [Aspose::Font](../../)
* Library [Aspose.Font for C++](../../../)
