---
title: "System::UriComponents enum"
linktitle: "UriComponents"
second_title: "Aspose.Font C++ için"
description: "System::UriComponents enum. C++'da URI bileşenlerini temsil eder."
type: docs
weight: 9900
url: /tr/cpp/system/uricomponents/
---
## UriComponents enum


URI bileşenlerini temsil eder.

```cpp
enum class UriComponents
```

### Values

| Name | Value | Açıklama |
| --- | --- | --- |
| Şema | 1 | Scheme verisi. |
| UserInfo | 2 | UserInfo verisi. |
| Host | 4 | Host verisi. |
| Port | 8 | Port verisi. |
| SchemeAndServer | n/a | Scheme, Host ve Port verisi. |
| Yol | 16 | LocalPath verisi. |
| Sorgu | 32 | Query verisi. |
| PathAndQuery | n/a | LocalPath ve Query verisi. |
| HttpRequestUrl | n/a | Scheme, Host, Port, Query ve LocalPath verisi. |
| Fragment | 64 | Fragment verisi. |
| AbsoluteUri | n/a | Scheme, Host, Port, Quer, LocalPath ve Fragment verisi. |
| StrongPort | 128 | Bağlantı noktası verisi; eğer bağlantı noktası verisi [Uri](../uri/) içinde bulunmuyorsa ve Şema'ya bir varsayılan bağlantı noktası atanmışsa, varsayılan bağlantı noktası döndürülür; varsayılan bağlantı noktası yoksa, -1 döndürülür. |
| HostAndPort | n/a | Ana bilgisayar ve Bağlantı noktası verileri; eğer bağlantı noktası verisi [Uri](../uri/) içinde bulunmuyorsa ve Şema'ya bir varsayılan bağlantı noktası atanmışsa, varsayılan bağlantı noktası döndürülür. Varsayılan bağlantı noktası yoksa, -1 döndürülür. |
| StrongAuthority | n/a | UserInfo, Ana bilgisayar ve Bağlantı noktası verileri. Eğer [Uri](../uri/) içinde bağlantı noktası verisi yoksa ve Şema'ya bir varsayılan bağlantı noktası atanmışsa, varsayılan bağlantı noktası döndürülür. Varsayılan bağlantı noktası yoksa, -1 döndürülür. |
| NormalizedHost | 256 |  |
| KeepDelimiter | 1073741824 | Ayırıcıyı dahil edilmesi gerektiğini belirtir. |
| SerializationInfoString | n/a | Tam [Uri](../uri/) bağlamı, [Uri](../uri/) Serileştiricileri için gereklidir. Bağlam IPv6 kapsamını içerir. |

## Ayrıca Bakınız

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
