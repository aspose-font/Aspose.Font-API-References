---
title: "System ad alanı"
linktitle: "System"
second_title: "Aspose.Font C++ için"
description: "C++'ta System ad alanı nasıl kullanılır."
type: docs
weight: 2700
url: /tr/cpp/system/
---



## Sınıflar

| Sınıf | Açıklama |
| --- | --- |
| [Activator](./activator/) | Nesne türleri oluşturmak için yöntemler içerir. |
| [AppDomain](./appdomain/) |  |
| [Array](./array/) | Dizi veri yapısını temsil eden sınıf. Bu sınıfın nesneleri yalnızca [System::MakeArray()](./makearray/) ve [System::MakeObject()](./makeobject/) işlevleri kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ArrayBase](./arraybase/) | Tüm diziler için soyut temel sınıf olan [System.Array](./array/) sınıfının sahte (dummy) sürümü isteğe bağlı olarak işlevsellik eklenebilir. |
| [ArraySegment](./arraysegment/) | Tek boyutlu dizinin bir segmentini temsil eder. Bu tip yığına (stack) ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [Attribute](./attribute/) | Özel öznitelikler için temel sınıf. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [BitConverter](./bitconverter/) | Bayt dizisini bir değer tipine ve tersine dönüştüren yöntemler içerir. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın. |
| [Boolean](./boolean/) | [System.Boolean](./boolean/) .[Net](../system.net/) tipinin statik üyelerini tutan sınıf. |
| [BoxedEnum](./boxedenum/) | Kutu içine alınmış bir enum değerini temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [BoxedValue](./boxedvalue/) | Kutu içine alınmış bir değeri temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [BoxedValueBase](./boxedvaluebase/) | Kutu içine alınmış bir değeri temsil eden türev sınıfın bazı temel yöntemlerini uygulayan ve bir arayüz tanımlayan temel sınıf. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığına (stack) ya da operator new ile asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Buffer](./buffer/) | Ham bayt dizilerini işleyen yöntemler içerir. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın. |
| [Byte](./byte/) | İşaretsiz 8-bit tamsayıyla çalışmak için yöntemler içerir. |
| [Char](./char/) | UTF-16 kod birimleri olarak temsil edilen karakterlerin işlenmesi için yöntemler sağlar. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın. |
| [Comparison](./comparison/) | Aynı tipte iki nesneyi karşılaştıran yönteme işaretçi temsil eder. Bu tip yığına (stack) ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [Console](./console/) | Verileri standart çıktı akışına göndermek için yöntemler sağlar. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın. |
| [ConsoleOutput](./consoleoutput/) | Standart çıktı akışını temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [DateTime](./datetime/) | Zaman continuumunda belirli bir tarih ve saat değerini temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [DateTimeOffset](./datetimeoffset/) | Koordinatlı Evrensel Zaman'a (UTC) göre tarih ve günün saatini içerir. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [DBNull](./dbnull/) | Mevcut olmayan bir değeri temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Decimal](./decimal/) | Ondalık bir sayıyı temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [DefaultBoxedValue](./defaultboxedvalue/) | [BoxedValue](./boxedvalue/) sınıfı uygulaması. Ortak kodu çoğaltmadan BoxingValue özelleştirmelerinin bildirilmesine izin verir. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Delegate< ReturnType(ArgumentTypes...)>](./delegate_returntype(argumenttypes...)_/) | Bir fonksiyon, yöntem veya fonksiyon nesnesine işaretçiyi temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [DynamicWeakPtr](./dynamicweakptr/) | Depolanan nesnenin şablon argümanlarının işaretçi modlarını izleyen ve her atamadan sonra güncelleyen akıllı işaretçi sınıfı. Bu tip, diğer nesnenin silinmesini yönetmek için bir işaretçidir. Yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da const referansla geçirilmelidir. |
| [EnumValues](./enumvalues/) | **E** enum tipinin sabitleri hakkında meta bilgi sağlar. |
| [EnumValuesBase](./enumvaluesbase/) | Enum tipinin meta bilgisini temsil eden bir sınıf için temel sınıf. |
| [EventArgs](./eventargs/) | Bir olay tetiklendiğinde olay abonelerine geçirilen bağlamı temsil eden sınıflar için temel sınıf. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle asla oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ExceptionWrapper](./exceptionwrapper/) | [Exception](./exception/) sınıfından türetilen istisnaların sarmalayıcısını temsil eden şablon. |
| [FlagsAttribute](./flagsattribute/) | Bir enumun bit alanı olarak ele alınabileceğini gösterir; yani bir küme. |
| [Func](./func/) | Fonksiyon temsilcisi. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [GC](./gc/) | Hiçbir şey yapmayan bir stub gibi davranan taklit bir Çöp Toplama'yı temsil eder. Bu, örnek hizmeti olmayan statik bir tiptir. Onun örneklerini hiçbir şekilde oluşturmayın. |
| [Guid](./guid/) | Genel Benzersiz Tanımlayıcıyı temsil eder. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tür nesneleri yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [HexConverter](./hexconverter/) |  |
| [IAsyncResult](./iasyncresult/) | Asenkron işlemin durumunu temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ICloneable](./icloneable/) | Bir nesnenin klonlanmasını sağlayan bir yöntemi tanımlar – nesnenin bir kopyasını oluşturur. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IComparable](./icomparable/) | İki nesneyi karşılaştıran bir yöntemi tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IConvertible](./iconvertible/) | Uygulayan referans veya değer tipinin değerini eşdeğer bir değere sahip ortak dil çalışma zamanı tipine dönüştüren yöntemleri tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [ICustomFormatter](./icustomformatter/) | Belirtilen nesne tarafından temsil edilen bir değerin dize gösteriminin özel biçimlendirmesini yapan bir yöntemi tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IDisposable](./idisposable/) | Mevcut nesnenin sahip olduğu kaynakları serbest bırakan bir yöntemi tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IEquatable](./iequatable/) | İki nesnenin eşitliğini belirleyen bir yöntemi tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IFormatProvider](./iformatprovider/) | Biçimlendirme bilgisi sağlayan bir yöntemi tanımlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak tahsis edilmelidir. Bu tür bir örnek yığına (stack) ya da new operatörüyle oluşturulmaz; aksi takdirde çalışma zamanı hataları ve/veya doğrulama hataları ortaya çıkar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [IFormattable](./iformattable/) | Belirtilen biçim dizesi ve biçim sağlayıcıyı kullanarak mevcut nesnenin değerini biçimlendiren bir yöntemi tanımlar. |
| [Index](./index/) | Bir koleksiyondaki bir indeksi temsil eder. İndeks, başlangıçtan veya sondan olabilir. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [Int16](./int16/) | 16 bit tam sayı ile çalışmak için yöntemler içerir. |
| [Int32](./int32/) | 32 bit tam sayı ile çalışmak için yöntemler içerir. |
| [Int64](./int64/) | 64 bit tam sayı ile çalışmak için yöntemler içerir. |
| [LockContext](./lockcontext/) | C# lock() ifadesini uygulayan koruma nesnesi. |
| [MarshalByRefObject](./marshalbyrefobject/) | Uzak nesne iletişimi etkin uygulamalarda, uygulama alanı sınırları arasında nesnelere erişim sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Marvin](./marvin/) |  |
| [Memory](./memory/) | Bir dizi tarafından desteklenen değiştirilebilir bir bellek segmentini temsil eder. |
| [MulticastDelegate< ReturnType(ArgumentTypes...)>](./multicastdelegate_returntype(argumenttypes...)_/) | Delegate'ların bir koleksiyonunu temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [Nullable](./nullable/) | İleri bildirim. |
| [NullableUtils](./nullableutils/) | C# [System.Nullable](./nullable/) (tip argümanı olmadan) statik sınıfı temsil eder. C++'ta sınıf şablonlarını aşırı yükleyemediği için orijinal adı kullanılamaz. Null atanabilen bir değer tipini destekler. Bu sınıf miras alınamaz. |
| [Object](./object/) | C#'ta [System.Object](./object/) sınıfı için mevcut yöntemlerin kullanılmasını sağlayan temel sınıf. Çevrilmiş ortamda kullanılan tüm basit olmayan sınıflar bu sınıftan türemelidir. |
| [ObjectExt](./objectext/) | C++'ta nesne olmayan tipler (dizeler, sayılar vb.) için çağrılan C# [Object](./object/) yöntemlerini taklit eden statik yöntemler sağlar. Bu, örnek hizmeti olmayan bir statik tiptir. Herhangi bir yolla onun örneklerini asla oluşturmayın. |
| [ObjectType](./objecttype/) | Nesne tipi alıcılarını uygulayan statik yöntemler sağlar. Bu, örnek hizmeti olmayan bir statik tiptir. Herhangi bir yolla onun örneklerini asla oluşturmayın. |
| [OperatingSystem](./operatingsystem/) | Belirli bir işletim sistemini temsil eder ve onun hakkında bilgi sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Random](./random/) | Yarı rastgele sayı üreteci temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak allocate edilmelidir. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisiyle sarmalayın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Range](./range/) | Başlangıç ve bitiş indeksi içeren bir aralığı temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [ReadOnlyMemory](./readonlymemory/) | Bir dizi tarafından desteklenen yalnızca okunabilir bir bellek segmentini temsil eder. |
| [ReadOnlySpan](./readonlyspan/) | [Span](./span/) sınıfı içinde kullanılmak üzere ileri bildirim. |
| [ScopedCulture](./scopedculture/) | Kapsam içinde kullanılan bir kültürü temsil eder. |
| [SequencePosition](./sequenceposition/) | Bir dizideki bir öğenin konumunu temsil eder. Genellikle bir ReadOnlySequence tarafından tutulan bir segment nesnesine referans ve o segmente bir tamsayı ofseti sarar. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [SmartPtr](./smartptr/) | Yığın üzerinde tahsis edilen tipleri sarmak için gösterici sınıfı. [Object](./object/) sınıflarını miras alan sınıfların belleğini yönetmek için kullanın. Bu gösterici türü, içsel gösterici (intrusive pointer) semantiğini izler. Referans sayacı ya [Object](./object/) içinde ya da [Object](./object/) örneğine sıkı sıkıya bağlı sayaç yapısında depolanır. Her durumda, tüm [SmartPtr](./smartptr/) örnekleri, nasıl oluşturulurlarsa oluştursunlar, tek sahiplik grubunu oluşturur; bu, std::shared_ptr sınıfının davranışının tersidir. Ham göstericiyi [SmartPtr](./smartptr/)&#39;a dönüştürmek, aynı nesneye ortak referanslar tutan başka [SmartPtr](./smartptr/) örnekleri olduğu sürece güvenlidir. [SmartPtr](./smartptr/) sınıfı örneği iki durumdan birinde olabilir: ortak gösterici ve zayıf gösterici. Nesnenin yaşamını sürdürmek için ortak referans sayısının pozitif olması gerekir. Hem zayıf hem de ortak göstericiler, işaret edilen nesneye (metot çağırmak, alanları okumak veya yazmak vb.) erişmek için kullanılabilir, ancak zayıf göstericiler ortak gösterici referans sayımına katılmaz. [Object](./object/) son 'ortak' [SmartPtr](./smartptr/) göstericisi yok edildiğinde silinir. Bu yüzden, nesne oluşturulurken veya yok edilirken başka ortak [SmartPtr](./smartptr/) göstericisi bulunmadığında bunun gerçekleşmediğinden emin olun. Bu sorunu düzeltmek için System::Object::ThisProtector koruma nesnelerini (C++ kodunda) veya CppCTORSelfReference ya da CppSelfReference özniteliğini (çevirilen C# kodunda) kullanın. Benzer şekilde, döngü referanslarını kırmak için [System::WeakPtr](./weakptr/) gösterici sınıfını veya [System::SmartPtrMode::Weak](./smartptrmode/) gösterici modunu (C++ kodunda) ya da CppWeakPtr özniteliğini (C# kodunda) kullanın. İki veya daha fazla nesne birbirini 'ortak' göstericilerle referanslarsa, hiç silinmezler. Gösterici türü (zayıf veya ortak) çalışma zamanında değiştirilecekse, [System::SmartPtr<T>::set_Mode()](./smartptr/set_mode/) metodunu veya [System::DynamicWeakPtr](./dynamicweakptr/) sınıfını kullanın. [SmartPtr](./smartptr/) sınıfı hiçbir sanal metoda sahip değildir. Kendi bellek yönetim stratejinizi oluşturuyorsanız yalnızca onu miras almanız gerekir. Bu tip, diğer nesnenin silinmesini yönetmek için bir göstericidir. Yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da const referansla geçirilmelidir. |
| [SmartPtrInfo](./smartptrinfo/) | Son tipini bilmeden [SmartPtr](./smartptr/)'in içeriğini test etmek ve değiştirmek için hizmet sınıfı. Çöp toplama ve döngü referanslarının tespiti vb. için kullanılır. Bunu 'göstericiye gösterici' olarak düşünün. [SmartPtr](./smartptr/)'in temel tipini kullanamıyoruz çünkü yok; bunun yerine bu 'info' sınıfını kullanıyoruz. |
| [Span](./span/) | Arbitrary (keyfi) belleğin kesintisiz bir bölgesini temsil eder; C++20'nin std::span'ına benzer. |
| [String](./string/) | [String](./string/) sınıfı kütüphane genelinde kullanılır. Kod çevirilirken C# [System.String](./string/) yerine geçer. Optimizasyon nedenleriyle bir [Object](./object/) alt sınıfı olarak kabul edilmez. Bu tip yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipteki nesneleri yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [StringComparer](./stringcomparer/) | Farklı karşılaştırma modlarını kullanarak dizeleri karşılaştırır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işleviyle tahsis edilmelidir. Bu tipin örneğini yığıt üzerinde veya operator new ile oluşturmayın; bu, çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman bir [System::SmartPtr](./smartptr/) göstericisine sarın ve bu göstericiyi fonksiyonlara argüman olarak geçirin. |
| [StringHashCompiletime](./stringhashcompiletime/) | C-dizgisinden bir hash değeri üreten yardımcı sınıf. |
| [TimeSpan](./timespan/) | Bir zaman aralığını temsil eder. Bu tip yığıt üzerinde tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipteki nesneleri yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [TimeZone](./timezone/) | Bir saat dilimini temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [TimeZoneInfo](./timezoneinfo/) | Belirli bir saat dilimini tanımlayan bir bilgiyi temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [Tuple](./tuple/) | Bir tuple veri yapısını temsil eden sınıf. Azami öğe sayısı 8'tir. |
| [TupleFactory](./tuplefactory/) | Tuple nesneleri oluşturmak için statik yöntemler sağlar. |
| [TypeInfo](./typeinfo/) | Belirli bir tipi temsil eder ve onun hakkında bilgi sağlar. |
| [Uri](./uri/) | Birleşik kaynak tanımlayıcı. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [UriBuilder](./uribuilder/) | Evrensel kaynak tanımlayıcılarını (URI'ler) oluşturmak ve değiştirmek için yöntemler sağlar. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [UriParser](./uriparser/) | Yeni bir URI şemasını ayrıştırmak için kullanılır. Bu sınıfın nesneleri yalnızca [System::MakeObject()](./makeobject/) işlevi kullanılarak ayrılmalıdır. Bu tipin örneğini yığıt üzerinde veya new operatörüyle oluşturmaya çalışmayın, çünkü çalışma zamanı hatalarına ve/veya doğrulama hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](./smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirin. |
| [UriShim](./urishim/) | Servis sınıfı. |
| [ValueTuple](./valuetuple/) | [ValueTuple](./valuetuple/) veri yapısını temsil eden sınıf. |
| [ValueType](./valuetype/) | Performans nedenleriyle [Object](./object/) kalıtımı kesilen değer tipleri için temel sınıf. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [Version](./version/) | Bir sürüm numarasını temsil eder. Bu tip yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tipin nesnelerini yönetmek için [System::SmartPtr](./smartptr/) sınıfını asla kullanmayın. |
| [Void](./void/) |  |
| [WeakPtr](./weakptr/) | [System::SmartPtr](./smartptr/) sınıfının, oluşturulurken kendisini zayıf moda ayarlayan alt sınıfı. Lütfen bu sınıfın örneğinin her zaman zayıf modda kalacağını garanti etmediğini, çünkü [set_Mode()](./smartptr/set_mode/) hâlâ erişilebilir olduğunu unutmayın. Bu tip, diğer nesnelerin silinmesini yönetmek için bir işaretçidir. Yığıt üzerinde ayrılmalı ve fonksiyonlara değer ya da const referans olarak geçirilmelidir. |
| [WeakReference](./weakreference/) | Bir nesneyi referans alırken onun silinmesine izin veren zayıf referansı temsil eder. |
| [WeakReference< T >](./weakreference_t_/) | Bir nesneyi referans alırken onun silinmesine izin veren zayıf referansı temsil eder. |
| [WeakReference<>](./weakreference__/) | Bir nesneyi referans alırken onun silinmesine izin veren zayıf referansı temsil eder. |
## Enums

| Enum | Açıklama |
| --- | --- |
| [Base64FormattingOptions](./base64formattingoptions/) | Base-64 kodlu verinin farklı formatlarını temsil eden değerleri içeren enum. |
| [DateTimeKind](./datetimekind/) | Tarih ve zaman türlerini temsil eden enum değerleri. |
| [DayOfWeek](./dayofweek/) | Haftanın gününü temsil eden enum. |
| [EnvironmentVariableTarget](./environmentvariabletarget/) | Ortam değişkeninin konumunu belirtir. |
| [ExceptionArgument](./exceptionargument/) |  |
| [MidpointRounding](./midpointrounding/) | Yuvarlama işlevlerinin davranışını belirtir. |
| [PlatformID](./platformid/) | Bir işletim sistemi platformunu temsil eder. |
| [SmartPtrMode](./smartptrmode/) | [SmartPtr](./smartptr/) işaretçi türü: zayıf veya paylaşımlı. Nesnenin silinip silinmeyeceği kararı verilirken işaretçinin sayılıp sayılmayacağını tanımlar. |
| [StringComparison](./stringcomparison/) | Dize karşılaştırma stilini tanımlar. |
| [StringSplitOptions](./stringsplitoptions/) | Dize bölme davranışını belirler. |
| [TypeCode](./typecode/) | Bir nesnenin tipini temsil eder. |
| [UriComponents](./uricomponents/) | URI bileşenlerini temsil eder. |
| [UriFormat](./uriformat/) | URI'nin nasıl kaçtığını belirtir. |
| [UriHostNameType](./urihostnametype/) | Ana bilgisayar adının türünü temsil eder. |
| [UriKind](./urikind/) | URI türlerini temsil eder. |
| [UriPartial](./uripartial/) | URI'nin parçalarını [Uri.GetLeftPart](./uri/getleftpart/) yöntemi için temsil eder. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [Action](./action/) | Geri dönüş değeri olmayan yöntemlere referans veren temsilci türü. |
| [AggregateException](./aggregateexception/) |  |
| [ArgumentException](./argumentexception/) |  |
| [ArgumentOutOfRangeException](./argumentoutofrangeexception/) |  |
| [ArrayPtr](./arrayptr/) | 'diziye işaretçi' türü için takma ad. |
| [AsyncCallback](./asynccallback/) | Asenkron işlem tamamlandığında çağrılacak yöntemi temsil eden bir temsilci türü. |
| [BadImageFormatException](./badimageformatexception/) | Dinamik bağlantı kitaplığı (DLL) veya yürütülebilir programın dosya görüntüsü geçersiz olduğunda atılan istisna. [BadImageFormatException](./badimageformatexception/) sınıfı örneklerini asla [System::SmartPtr](./smartptr/) içine sarmayın. |
| [ByteArrayPtr](./bytearrayptr/) | İmzalı olmayan 8-bit tamsayı dizisine işaret eden akıllı işaretçi nesnesi için bir takma ad. |
| [Converter](./converter/) | Tek bir **TInput** türünde argüman kabul eden ve **TOutput** türünde bir değer döndüren çağrılabilir varlığa işaretçiyi temsil eder. |
| [DecoderFallbackBufferPtr](./decoderfallbackbufferptr/) | [System::Text::DecoderFallbackBuffer](../system.text/decoderfallbackbuffer/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [DecoderFallbackPtr](./decoderfallbackptr/) | [System::Text::DecoderFallback](../system.text/decoderfallback/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [DecoderPtr](./decoderptr/) | [System::Text::Decoder](../system.text/decoder/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [DecoderReplacementFallbackPtr](./decoderreplacementfallbackptr/) | [System::Text::DecoderReplacementFallback](../system.text/decoderreplacementfallback/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [DirectoryInfoPtr](./directoryinfoptr/) | [System::IO::DirectoryInfo](../system.io/directoryinfo/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncoderFallbackBufferPtr](./encoderfallbackbufferptr/) | [System::Text::EncoderFallbackBuffer](../system.text/encoderfallbackbuffer/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncoderFallbackPtr](./encoderfallbackptr/) | [System::Text::EncoderFallback](../system.text/encoderfallback/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncoderPtr](./encoderptr/) | [System::Text::Encoder](../system.text/encoder/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncoderReplacementFallbackBufferPtr](./encoderreplacementfallbackbufferptr/) | [System::Text::EncoderReplacementFallbackBuffer](../system.text/encoderreplacementfallbackbuffer/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncoderReplacementFallbackPtr](./encoderreplacementfallbackptr/) | [System::Text::EncoderReplacementFallback](../system.text/encoderreplacementfallback/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncodingInfoPtr](./encodinginfoptr/) | [System::Text::EncodingInfo](../system.text/encodinginfo/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [EncodingPtr](./encodingptr/) | [System::Text::Encoding](../system.text/encoding/) sınıfının bir örneğine işaret eden akıllı işaretçi için bir takma ad. |
| [Event](./event/) | Bir olayı temsil eder - abonelerin ilgi duydukları bir olay hakkında temsilci çağrısı yoluyla bilgilendirildiği bir mekanizma. |
| [EventArgsPtr](./eventargsptr/) | [EventArgs](./eventargs/) sınıfının bir örneğine ortak işaretçi. |
| [EventHandler](./eventhandler/) | Bir olaya tepki veren ve işleyen bir yöntemi temsil eder. Bu tür yığıt (stack) üzerinde ayrılmalı ve fonksiyonlara değer ya da referans olarak geçirilmelidir. Bu tür nesneleri yönetmek için asla [System::SmartPtr](./smartptr/) sınıfını kullanmayın. |
| [Exception](./exception/) | Details::Exception yerine kullanılacak takma ad. |
| [ExceptionPtr](./exceptionptr/) | İstisna sarmalayıcıları tarafından kullanılan tip takma adı. |
| [FileInfoPtr](./fileinfoptr/) | Bir [System::IO::FileInfo](../system.io/fileinfo/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [FileStreamPtr](./filestreamptr/) | Bir [System::IO::FileStream](../system.io/filestream/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [FileSystemInfoPtr](./filesysteminfoptr/) | Bir [System::IO::FileSystemInfo](../system.io/filesysteminfo/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [FunctionPtr](./functionptr/) | Varsayılan çağrı sözleşmesiyle fonksiyon tipi için bir takma ad. |
| [Held](./held/) |  |
| [IAsyncResultPtr](./iasyncresultptr/) | [IAsyncResult](./iasyncresult/) için paylaşımlı gösterici. |
| [IFormatProviderPtr](./iformatproviderptr/) | Bir [System::IFormatProvider](./iformatprovider/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [MakeConstRef_t](./makeconstref_t/) | [MakeConstRef](./makeconstref/) değiştiricisi için yardımcı tip. |
| [MemoryStreamPtr](./memorystreamptr/) | Bir [System::IO::MemoryStream](../system.io/memorystream/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [Predicate](./predicate/) | Bir önermeye işaret eden göstericiyi temsil eder - tek bir argüman kabul edip bool değer döndüren çağrılabilir bir varlık. |
| [RTaskPtr](./rtaskptr/) | Bir [System::Threading::Tasks::ResultTask](../system.threading.tasks/resulttask/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [SharedPtr](./sharedptr/) | Kütüphanede yaygın olarak kullanılan akıllı gösterici için takma ad. |
| [StreamPtr](./streamptr/) | Bir [System::IO::Stream](../system.io/stream/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [StreamReaderPtr](./streamreaderptr/) | Bir [System::IO::StreamReader](../system.io/streamreader/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [StreamWriterPtr](./streamwriterptr/) | Bir [System::IO::StreamWriter](../system.io/streamwriter/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [StringComparerPtr](./stringcomparerptr/) | [StringComparer](./stringcomparer/) sınıfının bir örneğine yönelik paylaşımlı gösterici için bir takma ad. |
| [TaskPtr](./taskptr/) | Bir [System::Threading::Tasks::Task](../system.threading.tasks/task/) sınıfının örneğine işaret eden akıllı gösterici için bir takma ad. |
| [TimeZoneInfoPtr](./timezoneinfoptr/) | [TimeZoneInfo](./timezoneinfo/) sınıfının bir örneğine yönelik paylaşımlı gösterici için takma ad. |
| [TimeZonePtr](./timezoneptr/) | [TimeZone](./timezone/) sınıfının bir örneğine yönelik paylaşımlı gösterici. |
## Functions

| Fonksiyon | Açıklama |
| --- | --- |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Build | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| BuildArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| BuildObject | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Cast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Dönüştür_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DönüştürEnumerableİle | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DönüştürEnumerableİle | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DönüştürEnumeratorİle | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| KontrollüDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Karşılaştır | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Karşılaştır | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| const_pointer_dönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ConstDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| KovaryantDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Varsayılan | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Varsayılan | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Atla | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| YapDenemeSonunda | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| YapDenemeSonunda | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| YapDenemeSonunda | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| dynamic_pointer_dönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştür_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DinamikDönüştürDizi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| EnumAdAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| EnumAdAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Eşittir | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Eşittir< double, double > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Eşittir< float, float > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AçıkDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ZorlaStatikDönüştür | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HerÜyeGVAdıİçin | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| GEşit | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Al | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| al_pointer | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HashKodunuAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HashKodunuAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HashKodunuAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HashKodunuAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| HashKodunuAl | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DahaBüyük | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| NesneyiBaşlat | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Mi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Mi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Mi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| parametreli_test_mi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| vp_test_mi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| EnumMetaBilgiTanımlıMi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| EnumMetaBilgiTanımlıMi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| SonsuzMu | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| NaNMi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| NegatifSonsuzMu | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| BoşMu | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PozitifSonsuzMu | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DemetMi | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ÜzerindeDöngü | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| KüçükEşit | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Küçük | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DiziOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DiziOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DiziOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsyncOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| AsyncOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| NesneOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| NesneOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| KapsamKoruyucuOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PaylaşımlıGöstericiOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PaylaşımlıGöstericiOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DemetOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DeğerAsyncOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| DeğerAsyncOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ZayıfGöstericiOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ZayıfGöstericiOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| YieldEnumerableOluştur | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| MakeYieldEnumerator | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| MemberwiseClone | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ObjectType::GetType< System::DateTime > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| ObjectType::GetType< System::String > | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator* | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator+ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator- | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator/ | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<< | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator<= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator>> | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| PrintTo | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Ref | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| SafeInvoke | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| Set | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_decrement_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_post_increment_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| setter_wrap | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| static_pointer_cast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCast_noexcept | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCastArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| StaticCastArray | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| TieTuple | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| With | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| With | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
