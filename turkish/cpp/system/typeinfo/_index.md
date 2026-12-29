---
title: "System::TypeInfo sınıfı"
linktitle: "TypeInfo"
second_title: "Aspose.Font C++ için"
description: "System::TypeInfo sınıfı. Belirli bir türü temsil eder ve C++'ta onun hakkında bilgi sağlar."
type: docs
weight: 7500
url: /tr/cpp/system/typeinfo/
---
## TypeInfo class


Belirli bir tipi temsil eder ve onun hakkında bilgi sağlar.

```cpp
class TypeInfo
```

## Nested classes

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AddAttribute](./addattribute/)(const ObjectPtr\&) | Belirtilen özniteliği türün öznitelikler listesine ekler. |
| [AddDefaultConstructor](./adddefaultconstructor/)() | T türü için varsayılan yapıcıyı ayarlar. |
| [AddDefaultConstructor](./adddefaultconstructor/)(DefaultConstructor) | Sınıf örneği oluşturan fonktör aracılığıyla varsayılan yapıcıyı ayarlar. |
| [AddMember](./addmember/)(const SharedPtr\<System::Reflection::MemberInfo\>\&) | Belirtilen üyeyi türün üyeler listesine ekler. |
| [AddMethod](./addmethod/)(const SharedPtr\<System::Reflection::MethodInfo\>\&) | Bir yöntemi türün yöntemler listesine ekler. |
| static [BoxedValueType](./boxedvaluetype/)() | Birden çok Boxed* sınıfı tarafından paylaşılacak [BoxedValue](./boxedvalue/) türü için benzersiz bir [TypeInfo](./) yapısı sağlar. |
| [Equals](./equals/)(const TypeInfo\&) const |  |
| [Equals](./equals/)() const | Geçerli türün belirtilen türle eşit olup olmadığını belirler. |
| [get_Assembly](./get_assembly/)() const | UYGULANMADI. Geçerli nesne tarafından temsil edilen türün bildirildiği derlemeye bir gösterici döndürür. |
| [get_AssemblyQualifiedName](./get_assemblyqualifiedname/)() const | UYGULANMADI. Geçerli nesne tarafından temsil edilen tipin derleme adı dahil tam nitelikli adını döndürür. |
| [get_BaseType](./get_basetype/)() const | Temel tip tanımlayıcısını döndürür. |
| [get_ContainsGenericParameters](./get_containsgenericparameters/)() const | Geçerli Type nesnesinin, belirli tiplerle değiştirilmemiş tip parametrelerine sahip olup olmadığını gösteren bir değer alır. |
| [get_DeclaredMember](./get_declaredmember/)(const String\&) const | Belirtilen ada sahip üyelerin listesini alır. |
| [get_FullName](./get_fullname/)() const | Geçerli nesne tarafından temsil edilen tipin (derleme adı olmadan) tam nitelikli adını döndürür. |
| [get_GenericTypeArguments](./get_generictypearguments/)() const | Bu tip için genel tip argümanlarının bir dizisini alır. |
| [get_IsAbstract](./get_isabstract/)() const | Type'ın soyut olup olmadığını ve geçersiz kılınması gerektiğini gösteren bir değer alır. |
| [get_IsArray](./get_isarray/)() const | Tipin bir dizi olup olmadığını gösteren bir değer alır. |
| [get_IsClass](./get_isclass/)() const | Type'ın bir sınıf veya temsilci olup olmadığını gösteren bir değer alır; yani değer tipi veya arayüz değildir. |
| [get_IsEnum](./get_isenum/)() const | Geçerli Type'ın bir enum olup olmadığını gösteren bir değer alır. |
| [get_IsGenericType](./get_isgenerictype/)() const |  |
| [get_IsGenericTypeDefinition](./get_isgenerictypedefinition/)() const | Geçerli Type'ın, diğer genel tiplerin oluşturulabileceği bir genel tip tanımı olup olmadığını gösteren bir değer alır. |
| [get_IsInterface](./get_isinterface/)() const | Type'ın bir arayüz olup olmadığını gösteren bir değer alır; yani sınıf veya değer tipi değildir. |
| [get_IsPublic](./get_ispublic/)() const | Type'ın public olup olmadığını gösteren bir değer alır. |
| [get_IsSealed](./get_issealed/)() const | Type'ın sealed olarak bildirildiğini gösteren bir değer alır. |
| [get_IsValueType](./get_isvaluetype/)() const | Type'ın bir değer tipi olup olmadığını gösteren bir değer alır. |
| [get_IsVisible](./get_isvisible/)() const | Type'ın derleme dışındaki kod tarafından erişilebilir olup olmadığını gösteren bir değer alır. |
| [get_Name](./get_name/)() const | Geçerli nesne tarafından temsil edilen tipin adını döndürür. |
| [get_Namespace](./get_namespace/)() const | Type'ın ad alanını alır. |
| [GetConstructor](./getconstructor/)(const ArrayPtr\<TypeInfo\>\&) const | Belirtilen dizideki tiplerle eşleşen parametrelere sahip public örnek yapıcıyı arar. |
| [GetConstructors](./getconstructors/)(System::Reflection::BindingFlags) const | Belirtilen BindingFlags kullanılarak geçerli Type için tanımlı yapıcıları arar. |
| [GetConstructors](./getconstructors/)() const | Geçerli Type için tanımlı tüm public yapıcıları döndürür. |
| [GetCustomAttribute](./getcustomattribute/)(const TypeInfo\&) const | Belirtilen tipe sahip ve geçerli nesne tarafından temsil edilen tipe uygulanmış özel özniteliği arar. |
| [GetCustomAttributes](./getcustomattributes/)() const | Tipe uygulanan tüm özel öznitelikleri temsil eden nesneleri içeren bir dizi döndürür. |
| [GetCustomAttributes](./getcustomattributes/)(const TypeInfo\&, bool) const | Tipe uygulanan belirli öznitelikleri temsil eden nesneleri içeren bir dizi döndürür. |
| [GetElementType](./getelementtype/)() const | UYGULANMADI. |
| [GetField](./getfield/)(const System::String\&, System::Reflection::BindingFlags) const | Belirtilen bağlama kısıtlamalarını kullanarak belirtilen alanı arar. |
| [GetFields](./getfields/)(System::Reflection::BindingFlags) const | Belirtilen bağlama kısıtlamalarını kullanarak geçerli Tip için tanımlanan alanları arar. |
| [GetGenericArguments](./getgenericarguments/)() const | Bu tip için genel tip argümanlarının bir dizisini alır. |
| [GetHashCode](./gethashcode/)() const | Bu örnekle ilişkili bir karma kodu döndürür. |
| [GetInterfaces](./getinterfaces/)() const | Geçerli Tip tarafından uygulanmış veya miras alınmış tüm arabirimleri alır. |
| [GetMember](./getmember/)(const String\&) const | Belirtilen ada sahip üyelerin listesini alır. |
| [GetMethod](./getmethod/)(const String\&) const | Belirtilen ada sahip yöntemi alır. |
| [GetMethods](./getmethods/)(System::Reflection::BindingFlags) const | Belirtilen bağlama kısıtlamalarını kullanarak geçerli Tip için tanımlanan yöntemleri arar. |
| [GetMethods](./getmethods/)() const | Geçerli Tipin tüm genel yöntemlerini döndürür. |
| [GetProperties](./getproperties/)() const | Geçerli Tipin tüm genel özelliklerini döndürür. |
| [GetProperties](./getproperties/)(System::Reflection::BindingFlags) const | Belirtilen bağlama kısıtlamalarını kullanarak geçerli Tipin özelliklerini arar. |
| [GetTemplParamType](./gettemplparamtype/)() const | Şablon parametresi tip tanımlayıcısını alır. |
| [Hash](./hash/)() const | Geçerli nesne tarafından temsil edilen tip ile ilişkili bir karma değeri döndürür. |
| [IsAssignableFrom](./isassignablefrom/)(const TypeInfo\&) const | Belirtilen tipin bir örneğinin geçerli tipin bir değişkenine atanıp atanamayacağını belirler. |
| [IsDefined](./isdefined/)(const TypeInfo\&, bool) const | UYGULANMADI. Belirtilen tipin veya türetilmiş tiplerinin bir veya daha fazla özniteliğinin bu üyeye uygulanıp uygulanmadığını gösterir. |
| [IsInstanceOfType](./isinstanceoftype/)(const SharedPtr\<Object\>\&) const | Belirtilen nesnenin geçerli tipin bir örneği olup olmadığını belirler. |
| [IsSubclassOf](./issubclassof/)(const TypeInfo\&) const | Geçerli nesne tarafından temsil edilen tipin belirtilen sınıfın bir alt sınıfı olup olmadığını belirler. |
| [operator!=](./operator!=/)(const TypeInfo\&) const | Geçerli ve belirtilen [TypeInfo](./) nesnelerinin eşit olmaması durumunu belirler. |
| [operator!=](./operator!=/)(std::nullptr_t) const | Geçerli [TypeInfo](./) nesnesinin null-nesne olmaması, yani bir tip temsil etmesi durumunu belirler. |
| [operator==](./operator==/)(const TypeInfo\&) const | Geçerli ve belirtilen [TypeInfo](./) nesnelerinin eşit olması durumunu belirler. |
| [operator==](./operator==/)(std::nullptr_t) const | Geçerli [TypeInfo](./) nesnesinin null-nesne olup olmadığı, yani herhangi bir tip temsil etmemesi durumunu belirler. |
| [reset](./reset/)() | [TypeInfo](./) nesnesini null olarak ayarlar. |
| [set_IsPublic](./set_ispublic/)(bool) | Genel bayrağını ayarlar. |
| [set_IsValueType](./set_isvaluetype/)(bool) | Tipin değer tipi olup olmadığını gösteren bir değeri ayarlar. |
| [SetBaseType](./setbasetype/)(GetTypeInfoFunPtr) | Temel tip tanımlayıcısını ayarlar. |
| [SetTemplParamType](./settemplparamtype/)(const TypeInfo\&) | Şablon parametresi tip tanımlayıcısını ayarlar. |
| static [StringHash](./stringhash/)(const char_t *) | Belirtilen dize için karma hesaplar. |
| [ToString](./tostring/)() const | Geçerli nesne tarafından temsil edilen tipin adını içeren bir dize döndürür. |
| static [Type](./type/)() | Bir [TypeInfo](./) nesnesi döndürür ve [TypeInfo](./) sınıfını temsil eder. |
| [TypeInfo](./typeinfo/)() | Varsayılan yapıcı (hiçbir tip ayarlanmamıştır). |
| [TypeInfo](./typeinfo/)(std::nullptr_t) | Null nesne yapıcı (hiçbir tip ayarlanmamıştır). |
| [TypeInfo](./typeinfo/)(const char_t *) | Yapıcı. |
| [TypeInfo](./typeinfo/)(const char_t *, uint32_t) | Yapıcı. |
| [TypeInfo](./typeinfo/)(const std::type_info\&) | Yapıcı. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static [EmptyType](./emptytype/) | Boş [TypeInfo](./) listesi temsil eden sabit. |
| static [EmptyTypes](./emptytypes/) | Boş [TypeInfo](./) listesi temsil eden sabit. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [DefaultConstructor](./defaultconstructor/) | Tip oluşturmak için fonksiyon işaretçisi. |
## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
