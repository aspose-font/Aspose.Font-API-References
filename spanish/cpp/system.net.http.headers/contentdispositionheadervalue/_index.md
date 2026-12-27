---
title: "System::Net::Http::Headers::ContentDispositionHeaderValue clase"
linktitle: "ContentDispositionHeaderValue"
second_title: "Aspose.Font para C++"
description: "System::Net::Http::Headers::ContentDispositionHeaderValue clase. Representa un valor del encabezado ''Content-Disposition''. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 300
url: /es/cpp/system.net.http.headers/contentdispositionheadervalue/
---
## ContentDispositionHeaderValue class


Representa un valor del encabezado 'Content-Disposition'. Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
class ContentDispositionHeaderValue : public System::ICloneable
```

## Métodos

| Método | Descripción |
| --- | --- |
| [ContentDispositionHeaderValue](./contentdispositionheadervalue/)() | Construye una nueva instancia. |
| [ContentDispositionHeaderValue](./contentdispositionheadervalue/)(String) | Construye una nueva instancia. |
| [Equals](./equals/)(System::SharedPtr\<Object\>) override | Compara objetos usando la semántica de C# [Object.Equals](../../system/object/equals/). |
| [get_CreationDate](./get_creationdate/)() | Obtiene la fecha de creación del archivo. |
| [get_DispositionType](./get_dispositiontype/)() | Información RTTI. |
| [get_FileName](./get_filename/)() | Obtiene un valor que determina cómo construir un nombre de archivo para almacenar la carga útil del mensaje. Se utiliza cuando la entidad está separada y se almacena en un archivo independiente. |
| [get_FileNameStar](./get_filenamestar/)() | Obtiene un valor que determina cómo construir nombres de archivo para almacenar la carga útil del mensaje. Se usa cuando las entidades están separadas y almacenadas en archivos distintos. |
| [get_ModificationDate](./get_modificationdate/)() | Obtiene la fecha de modificación del archivo. |
| [get_Name](./get_name/)() | Obtiene un nombre para una parte del cuerpo del contenido. |
| [get_Parameters](./get_parameters/)() | Devuelve una colección de parámetros del encabezado 'Content-Disposition'. |
| [get_ReadDate](./get_readdate/)() | Obtiene la fecha en que el archivo fue leído por última vez. |
| [get_Size](./get_size/)() | Obtiene un tamaño aproximado del archivo. |
| static [GetDispositionTypeLength](./getdispositiontypelength/)(String, int32_t, System::SharedPtr\<Object\>\&) | Convierte una cadena pasada desde el índice especificado a una instancia de la clase [ContentDispositionHeaderValue](./). |
| [GetHashCode](./gethashcode/)() const override | Analógico del método C# [Object.GetHashCode()](../../system/object/gethashcode/). Permite generar hash de objetos personalizados. |
| static [Parse](./parse/)(String) | Convierte una cadena pasada a una instancia de la clase [ContentDispositionHeaderValue](./). |
| [set_CreationDate](./set_creationdate/)(Nullable\<DateTimeOffset\>) | Establece la fecha de creación del archivo. |
| [set_DispositionType](./set_dispositiontype/)(String) | Establece un tipo de disposición. |
| [set_FileName](./set_filename/)(String) | Establece un valor que determina cómo construir un nombre de archivo para almacenar la carga útil del mensaje. Se usa cuando la entidad está separada y almacenada en un archivo distinto. |
| [set_FileNameStar](./set_filenamestar/)(String) | Establece un valor que determina cómo construir nombres de archivo para almacenar la carga útil del mensaje. Se usa cuando las entidades están separadas y almacenadas en archivos distintos. |
| [set_ModificationDate](./set_modificationdate/)(Nullable\<DateTimeOffset\>) | Establece la fecha de modificación del archivo. |
| [set_Name](./set_name/)(String) | Establece un nombre para una parte del cuerpo del contenido. |
| [set_ReadDate](./set_readdate/)(Nullable\<DateTimeOffset\>) | Establece la fecha en que el archivo se leyó por última vez. |
| [set_Size](./set_size/)(Nullable\<int64_t\>) | Establece un tamaño aproximado del archivo. |
| [ToString](./tostring/)() const override | Análogo del método C# [Object.ToString()](../../system/object/tostring/). Permite convertir objetos personalizados a cadena. |
| static [TryParse](./tryparse/)(String, System::SharedPtr\<ContentDispositionHeaderValue\>\&) | Intenta convertir una cadena pasada a una instancia de la clase [ContentDispositionHeaderValue](./). |
## Ver también

* Class [ICloneable](../../system/icloneable/)
* Namespace [System::Net::Http::Headers](../)
* Library [Aspose.Font for C++](../../)
