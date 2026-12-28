---
title: "System::TimeZoneInfo sınıfı"
linktitle: "TimeZoneInfo"
second_title: "Aspose.Font C++ için"
description: "System::TimeZoneInfo sınıfı. Belirli bir saat dilimini tanımlayan bir bilgiyi temsil eder. Bu sınıfın nesneleri yalnızca System::MakeObject() işlevi kullanılarak allocate (ayrılmalıdır). Bu tipin örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya assert hatalarına yol açar. Bu sınıfı her zaman System::SmartPtr işaretçisine sarın ve bu işaretçiyi C++'da fonksiyonlara argüman olarak geçirmek için kullanın."
type: docs
weight: 7200
url: /tr/cpp/system/timezoneinfo/
---
## TimeZoneInfo class


Belirli bir saat dilimini tanımlayan bir bilgiyi temsil eder. Bu sınıfın nesneleri yalnızca [System::MakeObject()](../makeobject/) işlevi kullanılarak allocate (ayrılmalıdır). Bu tipin örneğini yığına (stack) veya new operatörüyle oluşturmayın, çünkü çalışma zamanı hatalarına ve/veya assert hatalarına yol açar. Bu sınıfı her zaman [System::SmartPtr](../smartptr/) işaretçisine sarın ve bu işaretçiyi fonksiyonlara argüman olarak geçirmek için kullanın.

```cpp
class TimeZoneInfo : public System::IEquatable<TimeZoneInfoPtr>
```

## Nested classes

* Class [AdjustmentRule](./adjustmentrule/)
* Class [TransitionTime](./transitiontime/)
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [ClearCachedData](./clearcacheddata/)() | Önbelleğe alınmış saat dilimi verilerini temizle. |
| static [ConvertTime](./converttime/)(DateTime, const TimeZoneInfoPtr\&, const TimeZoneInfoPtr\&) | [Convert](../convert/) zamanı bir saat diliminden diğerine. |
| static [ConvertTime](./converttime/)(const DateTimeOffset\&, const TimeZoneInfoPtr\&) | [Convert](../convert/) zamanı belirtilen bir saat dilimindeki zamana. |
| static [ConvertTime](./converttime/)(DateTime, const TimeZoneInfoPtr\&) | [Convert](../convert/) zamanı belirtilen bir saat dilimindeki zamana. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(DateTime, const String\&) | [Convert](../convert/) zamanı belirtilen bir saat dilimindeki zamana. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(const DateTimeOffset\&, const String\&) | [Convert](../convert/) zamanı belirtilen bir saat dilimindeki zamana. |
| static [ConvertTimeBySystemTimeZoneId](./converttimebysystemtimezoneid/)(DateTime, const String\&, const String\&) | [Convert](../convert/) zamanı belirtilen bir saat dilimindeki zamana. |
| static [ConvertTimeFromUtc](./converttimefromutc/)(DateTime, const TimeZoneInfoPtr\&) | UTC zamanını belirtilen bir saat dilimindeki zamana dönüştürür. |
| static [ConvertTimeToUtc](./converttimetoutc/)(DateTime, const TimeZoneInfoPtr\&) | Zamanı UTC zamanına dönüştürür. |
| static [ConvertTimeToUtc](./converttimetoutc/)(DateTime) | Zamanı UTC zamanına dönüştürür. |
| static [ConvertTimeToUtcNoThrow](./converttimetoutcnothrow/)(DateTime) | Zamanı UTC zamanına dönüştürür. DAHİLİ KULLANIM İÇİN. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&, const String\&, const ArrayPtr\<AdjustmentRulePtr\>\&, bool) | Özel bir saat dilimi oluşturur. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&, const String\&, const ArrayPtr\<AdjustmentRulePtr\>\&) | Özel bir saat dilimi oluşturur. |
| static [CreateCustomTimeZone](./createcustomtimezone/)(const String\&, TimeSpan, const String\&, const String\&) | Özel bir saat dilimi oluşturur. |
| [Equals](./equals/)(SharedPtr\<Object\>) override |  |
| [Equals](./equals/)(TimeZoneInfoPtr) override | Geçerli ve belirtilen nesnelerin eşit olup olmadığını belirler. |
| static [FindSystemTimeZoneById](./findsystemtimezonebyid/)(const String\&) | Belirtilen tanımlayıcıya sahip saat dilimini alır. |
| [get_BaseUtcOffset](./get_baseutcoffset/)() const | Geçerli saat diliminin standart zamanı ile UTC zamanı arasındaki zaman aralığını temsil eden bir [TimeSpan](../timespan/) örneği döndürür. |
| [get_DaylightName](./get_daylightname/)() const | Geçerli saat diliminin yaz saati uygulamasının adını alır. |
| [get_DisplayName](./get_displayname/)() const | Geçerli saat diliminin adını alır. |
| [get_Id](./get_id/)() const | Geçerli nesne tarafından temsil edilen saat diliminin tanımlayıcısını döndürür. |
| static [get_Local](./get_local/)() | Yerel bir saat dilimini temsil eden bir [TimeZoneInfo](./) örneği döndürür. |
| [get_StandardName](./get_standardname/)() const | Geçerli saat diliminin standart zamanının adını alır. |
| [get_SupportsDaylightSavingTime](./get_supportsdaylightsavingtime/)() const | Saat diliminin yaz saati kurallarına sahip olup olmadığını gösteren bayrağı alır. |
| static [get_Utc](./get_utc/)() | UTC saat dilimini temsil eden bir [TimeZoneInfo](./) örneği döndürür. |
| [GetAdjustmentRules](./getadjustmentrules/)() const | Geçerli [TimeZoneInfo](./) nesnesine uygulanan ayarlama kurallarını temsil eden [AdjustmentRule](./adjustmentrule/) nesnelerinden oluşan bir dizi döndürür. |
| [GetAmbiguousTimeOffsets](./getambiguoustimeoffsets/)(DateTime) const | Belirtilen bir tarih ve zamanın eşlenebileceği UTC tarih ve saatlerini alır. |
| [GetAmbiguousTimeOffsets](./getambiguoustimeoffsets/)(const DateTimeOffset\&) const | Belirtilen bir tarih ve zamanın eşlenebileceği UTC tarih ve saatlerini alır. |
| [GetHashCode](./gethashcode/)() const override | C# [Object.GetHashCode()](../object/gethashcode/) metodunun analoğu. Özel nesnelerin hashlenmesini sağlar. |
| static [GetSystemTimeZones](./getsystemtimezones/)() | Yerel sistemde mevcut olan tüm saat dilimlerinin sıralı koleksiyonunu alır. |
| [GetUtcOffset](./getutcoffset/)(DateTime) const | Belirtilen bir tarih ve zaman için bu saat dilimindeki zaman ile UTC saat dilimi arasındaki farkı hesaplar. |
| [GetUtcOffset](./getutcoffset/)(const DateTimeOffset\&) const | Belirtilen bir tarih ve zaman için bu saat dilimindeki zaman ile UTC saat dilimi arasındaki farkı hesaplar. |
| static [GetUtcOffsetFromUtc](./getutcoffsetfromutc/)(DateTime, const TimeZoneInfoPtr\&) | Belirtilen bir saat dilimindeki UTC tarih-zamanı için UTC ofsetini döndüren dahili yardımcı işlev. DAHİLİ KULLANIM İÇİN. |
| static [GetUtcOffsetFromUtc](./getutcoffsetfromutc/)(DateTime, const TimeZoneInfoPtr\&, bool\&, bool\&) | Belirtilen bir saat dilimindeki UTC tarih-zamanı için UTC ofsetini döndüren dahili yardımcı işlev. DAHİLİ KULLANIM İÇİN. |
| [GetUtcOffsetNoThrow](./getutcoffsetnothrow/)(DateTime) const | Belirtilen bir tarih ve zaman için bu saat dilimindeki zaman ile UTC saat dilimi arasındaki farkı hesaplar. DAHİLİ KULLANIM İÇİN. |
| [HasSameRules](./hassamerules/)(const TimeZoneInfoPtr\&) const | Geçerli ve başka bir saat diliminin aynı ayarlama kurallarına sahip olup olmadığını denetler. |
| [IsAmbiguousTime](./isambiguoustime/)(DateTime) const | Belirtilen tarih ve zamanın belirsiz olup olmadığını ve birden çok UTC zamanına eşlenebileceğini denetler. |
| [IsAmbiguousTime](./isambiguoustime/)(const DateTimeOffset\&) const | Belirtilen tarih ve zamanın belirsiz olup olmadığını ve birden çok UTC zamanına eşlenebileceğini denetler. |
| [IsDaylightSavingTime](./isdaylightsavingtime/)(DateTime) const | Belirtilen tarih ve zamanın yaz saati aralığı içinde olup olmadığını denetler. |
| [IsDaylightSavingTime](./isdaylightsavingtime/)(const DateTimeOffset\&) const | Belirtilen tarih ve zamanın yaz saati aralığı içinde olup olmadığını denetler. |
| [IsDaylightSavingTimeNoThrow](./isdaylightsavingtimenothrow/)(DateTime) const | Belirtilen tarih ve zamanın yaz saati aralığı içinde olup olmadığını denetler. |
| [IsInvalidTime](./isinvalidtime/)(DateTime) const | Belirtilen tarih ve zamanın geçersiz olup olmadığını kontrol eder. |
| [ToString](./tostring/)() const override | C# [Object.ToString()](../object/tostring/) metodunun benzeri. Özel nesnelerin dizeye dönüştürülmesini sağlar. |
| static [TransitionTimeToDateTime](./transitiontimetodatetime/)(int32_t, const TransitionTime\&) | Bir yılı ve [TransitionTime](./transitiontime/) değerini bir [DateTime](../datetime/) nesnesine dönüştüren yardımcı işlev. |
## Typedefs

| Typedef | Açıklama |
| --- | --- |
| [AdjustmentRulePtr](./adjustmentruleptr/) | [AdjustmentRule](./adjustmentrule/) sınıfının bir örneğine ortak gösterici için bir takma ad. |
## Ayrıca Bakınız

* Class [IEquatable](../iequatable/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
