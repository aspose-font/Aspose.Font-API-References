---
title: "System::Runtime::InteropServices::Marshal sınıfı"
linktitle: "Marshal"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::Marshal sınıfı. Yönlendirme (marshalling) uygulamasını sağlar. Yalnızca çevrilmiş kodla uyumluluk için, C++ tarafında yönetilen kod desteklenmediği için. Bu, örnek hizmeti olmayan statik bir türdür. C++'ta hiçbir şekilde onun örneklerini oluşturmamalısınız."
type: docs
weight: 100
url: /tr/cpp/system.runtime.interopservices/marshal/
---
## Marshal class


Marshalling uygulaması sağlar. Yalnızca çevrilen kodla uyumluluk için, C++ tarafında yönetilen kod desteklenmediği için. Bu, örnek hizmeti olmayan statik bir türdür. Herhangi bir şekilde onun örneklerini asla oluşturmayın.

```cpp
class Marshal
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| static [AllocHGlobal](./allochglobal/)(int32_t) | Yönetilmeyen belleği ayırır. |
| static [AllocHGlobal](./allochglobal/)(IntPtr) | Yönetilmeyen belleği ayırır. |
| static [Copy](./copy/)(const IntPtr, container\&&, int, int) | Uygular public static void Copy(IntPtr source, byte[] destination, int startIndex, int length) semantiğini. |
| static [Copy](./copy/)(const void *, container\&&, int, int) | Uygular public static void Copy(IntPtr source, byte[] destination, int startIndex, int length) semantiğini. |
| static [Copy](./copy/)(const container\&, int, void *, int) | Uygular public static void Copy(char[] source, int startIndex, IntPtr destination, int length). |
| static [Copy](./copy/)(const container\&, int, IntPtr, int) | Uygular public static void Copy(char[] source, int startIndex, IntPtr destination, int length). |
| static [FreeHGlobal](./freehglobal/)(IntPtr) | Yönetilmeyen belleği serbest bırakır. |
| static [GetDelegateForFunctionPointer](./getdelegateforfunctionpointer/)(IntPtr) | Yönetilmeyen bir fonksiyon işaretçisini belirtilen türde bir temsilciye dönüştürür. |
| static [GetHRForException](./gethrforexception/)(const System::Exception\&) | İstisna'dan HResult alır. |
| static [PtrToStringAnsi](./ptrtostringansi/)(IntPtr) | Yönetilmeyen sıfır sonlandırmalı UTF8 dizesinden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringAnsi](./ptrtostringansi/)(IntPtr, int) | Yönetilmeyen UTF8 dizesinden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringAuto](./ptrtostringauto/)(IntPtr) | Yönetilmeyen sıfır sonlandırmalı dizgeden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringAuto](./ptrtostringauto/)(IntPtr, int) | Yönetilmeyen dizgeden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringUni](./ptrtostringuni/)(IntPtr) | Yönetilmeyen sıfır sonlandırmalı unicode dizgeden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringUni](./ptrtostringuni/)(IntPtr, int) | Yönetilmeyen unicode dizgeden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringUTF8](./ptrtostringutf8/)(IntPtr) | Yönetilmeyen sıfır sonlandırmalı UTF8 dizesinden yönetilen bir [String](../../system/string/) oluşturur. |
| static [PtrToStringUTF8](./ptrtostringutf8/)(IntPtr, int) | Yönetilmeyen UTF8 dizesinden yönetilen bir [String](../../system/string/) oluşturur. |
| static [ReadByte](./readbyte/)(IntPtr, int) | Bellekten bayt okur. |
| static [ReadInt16](./readint16/)(IntPtr, int) | Bellekten short okur. |
| static [ReadInt32](./readint32/)(IntPtr, int) | Bellekten int okur. |
| static [ReadIntPtr](./readintptr/)(IntPtr, int) | Bellekten IntPtr okur. |
| static [SecureStringToGlobalAllocAnsi](./securestringtoglobalallocansi/)(const SharedPtr\<Security::SecureString\>\&) | Belirtilen güvenli dize içeriğini yönetilmeyen belleğe kopyalar, ANSI formatına dönüştürür. |
| static [SecureStringToGlobalAllocUnicode](./securestringtoglobalallocunicode/)(const SharedPtr\<Security::SecureString\>\&) | Belirtilen güvenli dize içeriğini yönetilmeyen belleğe kopyalar. |
| static [StringToHGlobalAnsi](./stringtohglobalansi/)(const String\&) | Belirtilen bir dize içeriğini yönetilmeyen belleğe kopyalar. |
| static [StringToHGlobalAuto](./stringtohglobalauto/)(const String\&) | Belirtilen bir dize içeriğini yönetilmeyen belleğe kopyalar, gerekirse ANSI formatına dönüştürür. |
| static [StringToHGlobalUni](./stringtohglobaluni/)(const String\&) | Belirtilen bir dize içeriğini yönetilmeyen belleğe kopyalar. |
| static [WriteByte](./writebyte/)(IntPtr, int, uint8_t) | Belleğe bayt yazar. |
| static [WriteByte](./writebyte/)(IntPtr, uint8_t) | Belleğe bayt yazar. |
| static [WriteInt16](./writeint16/)(IntPtr, int, int16_t) | Belleğe short yazar. |
| static [WriteInt32](./writeint32/)(IntPtr, int, int32_t) | Belleğe int yazar. |
| static [WriteInt64](./writeint64/)(IntPtr, int, int64_t) | Belleğe long yazar. |
| static [WriteIntPtr](./writeintptr/)(IntPtr, int, IntPtr) | Belleğe IntPtr yazar. |
| static [ZeroFreeGlobalAllocAnsi](./zerofreeglobalallocansi/)(IntPtr) | SecureStringToGlobalAllocAnsi yöntemi kullanılarak ayrılan yönetilmeyen dize işaretçisini serbest bırakır. |
| static [ZeroFreeGlobalAllocUnicode](./zerofreeglobalallocunicode/)(IntPtr) | SecureStringToGlobalAllocUnicode yöntemi kullanılarak tahsis edilen yönetilmeyen dize işaretçisini serbest bırakır. |
## Ayrıca Bakınız

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
