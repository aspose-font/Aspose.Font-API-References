---
title: "System::Drawing::FontConverter::ConvertTo método"
linktitle: "ConvertTo"
second_title: "Aspose.Font para C++"
description: "System::Drawing::FontConverter::ConvertTo método. Convierte el objeto a un tipo específico en C++."
type: docs
weight: 200
url: /es/cpp/system.drawing/fontconverter/convertto/
---
## FontConverter::ConvertTo(const System::SharedPtr\<ComponentModel::ITypeDescriptorContext\>\&, const System::SharedPtr\<System::Globalization::CultureInfo\>\&, const System::SharedPtr\<System::Object\>\&, const System::TypeInfo\&) method


Convierte el objeto a un tipo específico.

```cpp
System::SharedPtr<System::Object> System::Drawing::FontConverter::ConvertTo(const System::SharedPtr<ComponentModel::ITypeDescriptorContext> &context, const System::SharedPtr<System::Globalization::CultureInfo> &culture, const System::SharedPtr<System::Object> &value, const System::TypeInfo &destinationType) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| context | const System::SharedPtr\<ComponentModel::ITypeDescriptorContext\>\& | Información del contexto de conversión de [Object](../../../system/object/). |
| cultura | const System::SharedPtr\<System::Globalization::CultureInfo\>\& | Cultura a usar al convertir objetos. |
| value | const System::SharedPtr\<System::Object\>\& | Un objeto para convertir. |
| destinationType | const System::TypeInfo\& | Tipo al que convertir. |

### ReturnValue

Objeto convertido.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [ITypeDescriptorContext](../../../system.componentmodel/itypedescriptorcontext/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [FontConverter](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## FontConverter::ConvertTo(const System::SharedPtr\<ITypeDescriptorContext\>\&, const System::SharedPtr\<System::Globalization::CultureInfo\>\&, const System::SharedPtr\<System::Object\>\&, const System::TypeInfo\&) method


Convierte el objeto a un tipo específico.

```cpp
virtual System::SharedPtr<System::Object> System::ComponentModel::TypeConverter::ConvertTo(const System::SharedPtr<ITypeDescriptorContext> &context, const System::SharedPtr<System::Globalization::CultureInfo> &culture, const System::SharedPtr<System::Object> &value, const System::TypeInfo &destinationType)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| context | const System::SharedPtr\<ITypeDescriptorContext\>\& | Información del contexto de conversión de [Object](../../../system/object/). |
| cultura | const System::SharedPtr\<System::Globalization::CultureInfo\>\& | Cultura a usar al convertir objetos. |
| value | const System::SharedPtr\<System::Object\>\& | [Object](../../../system/object/) para convertir. |
| destinationType | const System::TypeInfo\& | Tipo al que convertir. |

### ReturnValue

Objeto convertido.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [CultureInfo](../../../system.globalization/cultureinfo/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [FontConverter](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
## FontConverter::ConvertTo(const System::SharedPtr\<System::Object\>\&, const System::TypeInfo\&) method


Convierte el objeto a un tipo específico.

```cpp
System::SharedPtr<System::Object> System::ComponentModel::TypeConverter::ConvertTo(const System::SharedPtr<System::Object> &value, const System::TypeInfo &destinationType)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const System::SharedPtr\<System::Object\>\& | [Object](../../../system/object/) para convertir. |
| destinationType | const System::TypeInfo\& | Tipo al que convertir. |

### ReturnValue

Objeto convertido.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [FontConverter](../)
* Namespace [System::Drawing](../../)
* Library [Aspose.Font for C++](../../../)
