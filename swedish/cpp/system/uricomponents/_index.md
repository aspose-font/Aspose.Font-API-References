---
title: "System::UriComponents-enum"
linktitle: "UriComponents"
second_title: "Aspose.Font för C++"
description: "System::UriComponents-enum. Representerar URI-komponenter i C++."
type: docs
weight: 9900
url: /sv/cpp/system/uricomponents/
---
## UriComponents enum


Representerar URI-komponenter.

```cpp
enum class UriComponents
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| Schema | 1 | Schemadatan. |
| UserInfo | 2 | UserInfo-data. |
| Host | 4 | Host‑data. |
| Port | 8 | Port‑data. |
| SchemeAndServer | n/a | Scheme, Host och Port‑data. |
| Sökväg | 16 | LocalPath‑data. |
| Frågeparameter | 32 | Query‑data. |
| PathAndQuery | n/a | LocalPath‑ och Query‑data. |
| HttpRequestUrl | n/a | Scheme, Host, Port, Query och LocalPath‑data. |
| Fragment | 64 | Fragment‑data. |
| AbsoluteUri | n/a | Scheme, Host, Port, Quer, LocalPath och Fragment‑data. |
| StrongPort | 128 | Port‑data; om port‑data inte finns i [Uri](../uri/) och en standardport har tilldelats Scheme, returneras standardporten; om det inte finns någon standardport, returneras -1. |
| HostAndPort | n/a | Host‑ och Port‑data; om port‑data inte finns i [Uri](../uri/) och en standardport har tilldelats Scheme, returneras standardporten. Om det inte finns någon standardport, returneras -1. |
| StrongAuthority | n/a | UserInfo‑, Host‑ och Port‑data. Om ingen port‑data finns i [Uri](../uri/) och en standardport har tilldelats Scheme, returneras standardporten. Om det inte finns någon standardport, returneras -1. |
| NormalizedHost | 256 |  |
| KeepDelimiter | 1073741824 | Anger att avgränsaren ska inkluderas. |
| SerializationInfoString | n/a | Den kompletta [Uri](../uri/)‑kontexten som behövs för [Uri](../uri/)‑serialisatorer. Kontexten inkluderar IPv6‑omfånget. |

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
