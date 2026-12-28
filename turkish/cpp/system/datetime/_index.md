---
title: "System::DateTime sınıfı"
linktitle: "DateTime"
second_title: "Aspose.Font C++ için"
description: "System::DateTime sınıfı. Zaman kontinuumunda belirli bir tarih ve saat değerini temsil eder. Bu tür, yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'da bu türün nesnelerini yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 1800
url: /tr/cpp/system/datetime/
---
## DateTime class


Zaman kontinuumunda belirli bir tarih ve saat değerini temsil eder. Bu tür, yığına tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu türün nesnelerini yönetmek için [System::SmartPtr](../smartptr/) sınıfını asla kullanmayın.

```cpp
class DateTime
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Add](./add/)(TimeSpan) const | Mevcut nesnenin temsil ettiği tarih ve saat değerine belirtilen zaman aralığının eklenmesiyle oluşan tarih ve saat değerini temsil eden yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddDays](./adddays/)(double) const | Mevcut nesnenin temsil ettiği değer ile belirtilen gün sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddHours](./addhours/)(double) const | Mevcut nesnenin temsil ettiği değer ile belirtilen saat sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddMilliseconds](./addmilliseconds/)(double) const | Mevcut nesnenin temsil ettiği değer ile belirtilen milisaniye sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddMinutes](./addminutes/)(double) const | Mevcut nesnenin temsil ettiği değer ile belirtilen dakika sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddMonths](./addmonths/)(int) const | Mevcut nesnenin temsil ettiği değer ile belirtilen ay sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddSeconds](./addseconds/)(double) const | Mevcut nesnenin temsil ettiği değer ile belirtilen saniye sayısının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıf örneği döndürür. |
| [AddTicks](./addticks/)(int64_t) const | Geçerli nesnenin temsil ettiği değer ile belirtilen 100 nanosaniye aralıklarının toplamı olan tarih ve saat değerini temsil eden yeni bir [DateTime](./) sınıfı örneği döndürür. |
| [AddYears](./addyears/)(int) const | Geçerli nesnenin temsil ettiği tarih ve saat değerine yıl bileşeni belirtilen sayı kadar artırılarak eşit olan yeni bir [DateTime](./) sınıfı örneği döndürür. |
| static [Compare](./compare/)(DateTime, DateTime) | Belirtilen [DateTime](./) sınıfı örnekleri tarafından temsil edilen iki değeri karşılaştırır ve değerlerin zaman çizelgesindeki göreceli konumlarını gösteren değeri döndürür. |
| [CompareTo](./compareto/)(DateTime) const | Geçerli nesne ve belirtilen [DateTime](./) sınıfı örneği tarafından temsil edilen iki tarih ve saat değerini karşılaştırır ve değerlerin zaman çizelgesindeki göreceli konumlarını gösteren değeri döndürür. |
| [DateTime](./datetime/)() | En küçük olası tarih ve saat değeri olan MinValue'ye eşit bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int) | Belirli bir yıl, ay ve gün olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, const SharedPtr\<Globalization::Calendar\>\&) | Belirtilen takvimde belirli bir yıl, ay ve gün olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, int, int, int) | Belirli bir yıl, ay, gün, saat, dakika ve saniye olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, int, int, int, DateTimeKind) | Belirli bir yıl, ay, gün, saat, dakika ve saniye olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&) | Belirtilen takvimde belirli bir yıl, ay, gün, saat, dakika ve saniye olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, int, int, int, int, DateTimeKind) | Belirli bir yıl, ay, gün, saat, dakika, saniye ve milisaniye olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int, int, int, int, int, int, int, const SharedPtr\<Globalization::Calendar\>\&, DateTimeKind) | Belirtilen takvimde belirli bir yıl, ay, gün, saat, dakika, saniye ve milisaniye olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int64_t, DateTimeKind) | Bir dizi tik olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. |
| [DateTime](./datetime/)(int64_t, DateTimeKind, bool) | Bir dizi tik olarak belirtilen bir tarih ve saat değerini temsil eden bir örnek oluşturur. DAHİLİ KULLANIM İÇİN. |
| [DateTime](./datetime/)(const DateTime\&) | Bir örneği kopya oluşturur. |
| static [DaysInMonth](./daysinmonth/)(int, int) | Belirtilen yılın belirtilen ayındaki gün sayısını döndürür. |
| static [Equals](./equals/)(DateTime, DateTime) | Belirtilen [DateTime](./) sınıfı örneklerinin aynı tarih ve saat değerini temsil edip etmediğini belirler. |
| [Equals](./equals/)(DateTime) const | Belirtilen [DateTime](./) sınıfı örneğinin geçerli nesneyle aynı tarih ve saat değerini temsil edip etmediğini belirler. |
| static [FromBinary](./frombinary/)(int64_t) | Belirtilen işaretsiz 64-bit tamsayıdan tarih ve saat değerini serileştirmeyi çözer ve yeni [DateTime](./) sınıfı örneğini bu değere ayarlar. |
| static [FromFileTime](./fromfiletime/)(int64_t) | Belirtilen Dosya zamanını yerel zamanla aynı tarih ve saat değerini temsil eden bir [DateTime](./) sınıfı örneğine dönüştürür. |
| static [FromFileTimeUtc](./fromfiletimeutc/)(int64_t) | Belirtilen Dosya zamanını UTC zamanı ile aynı tarih ve saat değerini temsil eden bir [DateTime](./) sınıfı örneğine dönüştürür. |
| static [FromOADate](./fromoadate/)(double) | Belirtilen OLE Automation Date'e eşdeğer tarih ve saat değerini temsil eden bir [DateTime](./) sınıfı örneği döndürür. |
| static [FromUnixTime](./fromunixtime/)(time_t) | Belirtilen Unix zaman değerini bir [DateTime](./) sınıfı örneğine dönüştürür. DAHİLİ KULLANIM İÇİN. |
| [get_Date](./get_date/)() const | Geçerli nesnenin temsil ettiği tarih ve saat değerinin tarih kısmını, zaman kısmının tüm bileşenleri 0 olarak ayarlanmış şekilde temsil eden yeni bir [DateTime](./) sınıfı örneği döndürür. |
| [get_Day](./get_day/)() const | Geçerli nesnenin temsil ettiği ay içindeki günün sıra numarasını döndürür. |
| [get_DayOfWeek](./get_dayofweek/)() const | Geçerli nesnenin temsil ettiği haftanın gününü temsil eden bir değer döndürür. |
| [get_DayOfYear](./get_dayofyear/)() const | Geçerli nesne tarafından temsil edilen yıl içindeki günün sıra numarasını döndürür. |
| [get_Hour](./get_hour/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin saat bileşenini döndürür. |
| [get_Kind](./get_kind/)() const | Geçerli nesne tarafından temsil edilen tarih ve saatin yerel mi yoksa UTC mi olduğunu ya da hiçbirini temsil etmediğini gösteren değeri döndürür. |
| [get_Millisecond](./get_millisecond/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin milisaniye bileşenini döndürür. |
| [get_Minute](./get_minute/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin dakika bileşenini döndürür. |
| [get_Month](./get_month/)() const | Geçerli nesne tarafından temsil edilen yıl içindeki ayın sıra numarasını döndürür. |
| static [get_Now](./get_now/)() | Geçerli zamanı yerel saat olarak temsil eden [DateTime](./) sınıfının bir örneğini döndürür. |
| [get_Second](./get_second/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin saniye bileşenini döndürür. |
| [get_Ticks](./get_ticks/)() const | Gregoryen takviminde 1 Ocak 0001, 0:00:00 UTC'den itibaren geçerli nesne tarafından temsil edilen tarih ve saate kadar geçen 100 nanosaniyelik aralıkların sayısını döndürür. |
| [get_TimeOfDay](./get_timeofday/)() const | Geçerli nesne tarafından temsil edilen günün başlangıcından, aynı nesne tarafından temsil edilen tarih ve saat değerine kadar olan zaman aralığını temsil eden değeri döndürür. |
| static [get_Today](./get_today/)() | Zaman kısmının tüm bileşenleri 0 olarak ayarlanmış geçerli tarihi temsil eden [DateTime](./) sınıfının bir örneğini döndürür. |
| static [get_UtcNow](./get_utcnow/)() | Geçerli zamanı UTC olarak temsil eden [DateTime](./) sınıfının bir örneğini döndürür. |
| [get_Year](./get_year/)() const | Geçerli nesne tarafından temsil edilen yılı döndürür. |
| [GetDateComponents](./getdatecomponents/)(int\&, int\&, int\&) const | Tarih bölümlerini alır. DAHİLİ KULLANIM İÇİN. |
| [GetDateTimeFormats](./getdatetimeformats/)() const | Standart tarih ve saat biçim belirteçlerinden biriyle biçimlendirilmiş geçerli nesnenin dize temsilini içeren her öğenin bir dize olduğu bir dizi döndürür. |
| [GetDateTimeFormats](./getdatetimeformats/)(char_t) const | Belirtilen standart tarih ve saat biçim belirteciyle biçimlendirilmiş geçerli nesnenin dize temsilini içeren her öğenin bir dize olduğu bir dizi döndürür. |
| [GetDateTimeFormats](./getdatetimeformats/)(const SharedPtr\<IFormatProvider\>\&) const | Standart tarih ve saat biçim belirteçlerinden biri ve belirtilen biçim sağlayıcıyla biçimlendirilmiş geçerli nesnenin dize temsilini içeren her öğenin bir dize olduğu bir dizi döndürür. |
| [GetDateTimeFormats](./getdatetimeformats/)(char_t, const SharedPtr\<IFormatProvider\>\&) const | Belirtilen standart tarih ve saat biçim belirteci ve biçim sağlayıcıyla biçimlendirilmiş geçerli nesnenin dize temsilini içeren her öğenin bir dize olduğu bir dizi döndürür. |
| [GetHashCode](./gethashcode/)() const | Geçerli nesne için bir karma kodu döndürür. |
| [IsDaylightSavingTime](./isdaylightsavingtime/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin geçerli saat dilimi için yaz saati uygulaması aralığına düşüp düşmediğini belirler. |
| static [IsLeapYear](./isleapyear/)(int) | Belirtilen yılın artık yıl olup olmadığını belirler. |
| [IsNull](./isnull/)() const |  |
| [operator!=](./operator!=/)(DateTime) const | Geçerli nesne ile belirtilen [DateTime](./) nesnesinin farklı tarih ve saat değerlerini temsil edip etmediğini belirler. |
| [operator!=](./operator!=/)(std::nullptr_t) const |  |
| [operator+](./operator+/)(TimeSpan) const | Geçerli nesne tarafından temsil edilen değer ile belirtilen zaman aralığının toplamını temsil eden tarih ve saat değerini gösteren yeni bir [DateTime](./) sınıfı örneği döndürür. |
| [operator+=](./operator+=/)(TimeSpan) | Geçerli nesneyi, geçerli nesne tarafından temsil edilen değer ile belirtilen zaman aralığının toplamı olan tarih ve saat değerine ayarlar. |
| [operator-](./operator-/)(TimeSpan) const | Geçerli nesne tarafından temsil edilen değerden belirtilen zaman aralığının çıkarılmasıyla elde edilen tarih ve saat değerini temsil eden yeni bir [DateTime](./) sınıfı örneği döndürür. |
| [operator-](./operator-/)(DateTime) const | Geçerli ve belirtilen nesneler tarafından temsil edilen tarih ve saat değerleri arasındaki zaman aralığını temsil eden bir [TimeSpan](../timespan/) sınıf örneği döndürür. |
| [operator-=](./operator-=/)(TimeSpan) | Geçerli nesneyi, geçerli nesne tarafından temsil edilen tarih ve saat değerinden belirtilen zaman aralığının çıkarılmasıyla elde edilen tarih ve saat değerine ayarlar. |
| [operator<](./operator_/)(DateTime) const | Geçerli nesnenin, belirtilen [DateTime](./) nesnesi tarafından temsil edilen değerden daha erken bir tarih ve saat değerini temsil edip etmediğini belirler. |
| [operator<](./operator_/)(std::nullptr_t) const |  |
| [operator<=](./operator_=/)(DateTime) const | Geçerli nesnenin, belirtilen [DateTime](./) nesnesi tarafından temsil edilen değerden daha erken ya da aynı tarih ve saat değerini temsil edip etmediğini belirler. |
| [operator<=](./operator_=/)(std::nullptr_t) const |  |
| [operator=](./operator=/)(const DateTime\&) | Belirtilen [DateTime](./) örneği tarafından temsil edilen değeri geçerli nesneye atar. |
| [operator==](./operator==/)(DateTime) const | Geçerli nesnenin ve belirtilen [DateTime](./) nesnesinin aynı tarih ve saat değerini temsil edip etmediğini belirler. |
| [operator==](./operator==/)(std::nullptr_t) const |  |
| [operator>](./operator_/)(DateTime) const | Geçerli nesnenin, belirtilen [DateTime](./) nesnesi tarafından temsil edilen değerden daha sonraki bir tarih ve saat değerini temsil edip etmediğini belirler. |
| [operator>](./operator_/)(std::nullptr_t) const |  |
| [operator>=](./operator_=/)(DateTime) const | Geçerli nesnenin, belirtilen [DateTime](./) nesnesi tarafından temsil edilen değerden daha sonraki ya da aynı tarih ve saat değerini temsil edip etmediğini belirler. |
| [operator>=](./operator_=/)(std::nullptr_t) const |  |
| static [Parse](./parse/)(const String\&) | Belirtilen tarih ve saat değerinin dize temsilini eşdeğer [DateTime](./) nesnesine dönüştürür. |
| static [Parse](./parse/)(const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | Belirtilen tarih ve saat değerinin dize temsilini, kültüre özgü biçim bilgilerini kullanarak eşdeğer [DateTime](./) nesnesine dönüştürür. |
| static [Parse](./parse/)(const String\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles) |  |
| static [Parse](./parse/)(const String\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles) |  |
| static [Parse](./parse/)(const String\&, std::nullptr_t, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | Belirtilen tarih ve saat değerinin dize temsilini, belirtilen biçim ve kültüre özgü biçim bilgilerini kullanarak eşdeğer [DateTime](./) nesnesine dönüştürür. Dize temsilinin biçimi belirtilen biçime tam olarak uymalıdır. Dönüştürme başarısız olursa bir istisna fırlatır. |
| static [ParseExact](./parseexact/)(const String\&, const String\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const String\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const String\&, std::nullptr_t, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles) | Belirtilen tarih ve saat değerinin dize temsilini, belirtilen biçimler, kültüre özgü biçim bilgileri ve stil kullanarak eşdeğer [DateTime](./) nesnesine dönüştürür. Dize temsilinin biçimi belirtilen biçimlerden bir veya daha fazlasına tam olarak uymalıdır. Dönüştürme başarısız olursa bir istisna fırlatır. |
| static [ParseExact](./parseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles) |  |
| static [ParseExact](./parseexact/)(const String\&, const ArrayPtr\<String\>\&, std::nullptr_t, Globalization::DateTimeStyles) |  |
| static [SpecifyKind](./specifykind/)(DateTime, DateTimeKind) | Belirtilen [DateTime](./) nesnesiyle aynı tik sayısını temsil eden ve argüman **kind** tarafından belirtilen şekilde yerel zaman, UTC zamanı ya da hiçbiri olarak temsil eden yeni bir [DateTime](./) nesnesi oluşturur. |
| [Subtract](./subtract/)(TimeSpan) const | Geçerli nesne tarafından temsil edilen değerden belirtilen zaman aralığının çıkarılmasıyla elde edilen tarih ve saat değerini temsil eden yeni bir [DateTime](./) sınıfı örneği döndürür. |
| [Subtract](./subtract/)(DateTime) const | Geçerli ve belirtilen nesneler tarafından temsil edilen tarih ve saat değerleri arasındaki zaman aralığını temsil eden [TimeSpan](../timespan/) sınıfının bir örneğini döndürür. |
| [ToBinary](./tobinary/)() const | Geçerli nesneyi serileştirir. |
| [ToFileTime](./tofiletime/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini Dosya zamanı olarak temsil eden bir değeri döndürür. |
| [ToFileTimeUtc](./tofiletimeutc/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini UTC Dosya zamanına dönüştürür. |
| [ToLocalTime](./tolocaltime/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini yerel zaman olarak temsil eden yeni bir [DateTime](./) sınıf örneğini döndürür. |
| [ToLongDateString](./tolongdatestring/)() const | Geçerli nesnenin uzun tarih dize temsilini içeren bir dize döndürür. |
| [ToLongTimeString](./tolongtimestring/)() const | Geçerli nesnenin uzun saat dize temsilini içeren bir dize döndürür. |
| [ToOADate](./tooadate/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini OLE Automation Date olarak döndürür. |
| [ToShortDateString](./toshortdatestring/)() const | Geçerli nesnenin kısa tarih dize temsilini içeren bir dize döndürür. |
| [ToShortTimeString](./toshorttimestring/)() const | Geçerli nesnenin kısa saat dize temsilini içeren bir dize döndürür. |
| [ToString](./tostring/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin, geçerli kültür tarafından tanımlanan biçimlendirme kurallarını kullanarak dize temsilini döndürür. |
| [ToString](./tostring/)(const String\&) const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin, belirtilen biçimi ve geçerli kültür tarafından tanımlanan biçimlendirme kurallarını kullanarak dize temsilini döndürür. |
| [ToString](./tostring/)(const SharedPtr\<IFormatProvider\>\&) const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin, belirtilen biçim bilgilerini kullanarak dize temsilini döndürür. |
| [ToString](./tostring/)(const SharedPtr\<Globalization::CultureInfo\>\&) const |  |
| [ToString](./tostring/)(const SharedPtr\<Globalization::DateTimeFormatInfo\>\&) const |  |
| [ToString](./tostring/)(std::nullptr_t) const |  |
| [ToString](./tostring/)(const String\&, const SharedPtr\<IFormatProvider\>\&) const | Geçerli nesne tarafından temsil edilen tarih ve saat değerinin, belirtilen biçim bilgilerini kullanarak dize temsilini döndürür. |
| [ToString](./tostring/)(const String\&, const SharedPtr\<Globalization::CultureInfo\>\&) const |  |
| [ToString](./tostring/)(const String\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&) const |  |
| [ToString](./tostring/)(const String\&, std::nullptr_t) const |  |
| [ToUniversalTime](./touniversaltime/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini UTC olarak temsil eden yeni bir [DateTime](./) sınıf örneğini döndürür. |
| [ToUnixTime](./tounixtime/)() const | Geçerli nesne tarafından temsil edilen tarih ve saat değerini Unix zamanı olarak temsil eden bir değer döndürür. DAHİL KULLANIM İÇİN. |
| static [TryParse](./tryparse/)(const String\&, DateTime\&) | Belirtilen tarih ve saat değerinin dize temsilini eşdeğer [DateTime](./) nesnesine dönüştürür. |
| static [TryParse](./tryparse/)(const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTime\&) | Belirtilen kültüre özgü biçim bilgisi ve stil kullanarak tarih ve saat değerinin belirtilen dize temsilini eşdeğer [DateTime](./) nesnesine dönüştürür. |
| static [TryParse](./tryparse/)(const String\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParse](./tryparse/)(const String\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParse](./tryparse/)(const String\&, std::nullptr_t, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const String\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTime\&) | Belirtilen biçim, kültüre özgü biçim bilgisi ve stil kullanarak tarih ve saat değerinin belirtilen dize temsilini eşdeğer [DateTime](./) nesnesine dönüştürür. Dize temsilinin biçimi belirtilen biçimle tam olarak eşleşmelidir. |
| static [TryParseExact](./tryparseexact/)(const String\&, const String\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const String\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const String\&, std::nullptr_t, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<IFormatProvider\>\&, Globalization::DateTimeStyles, DateTime\&) | Belirtilen biçimler, kültüre özgü biçim bilgisi ve stil kullanarak tarih ve saat değerinin belirtilen dize temsilini eşdeğer [DateTime](./) nesnesine dönüştürür. Dize temsilinin biçimi belirtilen biçimlerden bir veya daha fazlasıyla tam olarak eşleşmelidir. |
| static [TryParseExact](./tryparseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<Globalization::CultureInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const ArrayPtr\<String\>\&, const SharedPtr\<Globalization::DateTimeFormatInfo\>\&, Globalization::DateTimeStyles, DateTime\&) |  |
| static [TryParseExact](./tryparseexact/)(const String\&, const ArrayPtr\<String\>\&, std::nullptr_t, Globalization::DateTimeStyles, DateTime\&) |  |
| static [Type](./type/)() | Bu sınıf hakkında bilgi içeren bir [TypeInfo](../typeinfo/) nesnesi döndürür. |
## Alanlar

| Alan | Açıklama |
| --- | --- |
| static constexpr [MaxTicks](./maxticks/) | Minimum olası ve maksimum olası [DateTime](./) değeri arasındaki zaman aralığındaki 100 nanosaniye sayısı. |
| static [MaxValue](./maxvalue/) | Maksimum olası tarih ve saat değerini temsil eden bir [DateTime](./) sınıfı örneği. |
| static constexpr [MinTicks](./minticks/) | [DateTime](./) sınıfının bir örneğinin temsil edebileceği minimum tik sayısı. |
| static [MinValue](./minvalue/) | Minimum olası tarih ve saat değerini temsil eden bir [DateTime](./) sınıfı örneği. |
| static constexpr [TicksPerDay](./ticksperday/) | Bir günde bulunan tik sayısı. |
| static constexpr [TicksPerHour](./ticksperhour/) | Bir saatte bulunan tik sayısı. |
| static constexpr [TicksPerMicrosecond](./tickspermicrosecond/) | Bir mikrosaniyede bulunan tik sayısı. |
| static constexpr [TicksPerMillisecond](./tickspermillisecond/) | Bir milisaniyede bulunan tik sayısı. |
| static constexpr [TicksPerMinute](./ticksperminute/) | Bir dakikada bulunan tik sayısı. |
| static constexpr [TicksPerSecond](./tickspersecond/) | Bir saniyede bulunan tik sayısı. |
| static [UnixEpoch](./unixepoch/) | Unix epoch başlangıcını (1970.01.01 00:00:00) temsil eden bir [DateTime](./) sınıfı örneği. |
## Açıklamalar



```cpp
#include "system/console.h"
#include "system/date_time.h"

int main()
{
  using namespace System;

  // 'DateTime' sınıfı örneğini oluştur.
  DateTime dateTime{1990, 10, 30};

  // Örneği birden fazla biçimde yazdır.
  Console::WriteLine(dateTime.ToShortDateString());
  Console::WriteLine(dateTime.ToShortTimeString());
  Console::WriteLine(dateTime.ToString());

  return 0;
}
/*
This code example produces the following output:
30.10.1990
0:00
30.10.1990 0:00:00
*/
```

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
