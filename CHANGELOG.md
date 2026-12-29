
## 0.2.8-SNAPSHOT

- ?
- ?
- ?

## 0.2.7-SNAPSHOT

- update Rome to 2.2.0
- :link of an Atom feed with only a "self" link is that link, not nil
- slf4j-api is now 2.x: it ignores 1.7 backends, use a compatible one (e.g. logback 1.3+)
- dates with a compact offset (2024-01-01T10:00:00+0200) are parsed, not nil
- Atom 0.3 entries with line-wrapped base64 content are parsed instead of failing
- feeds with more than 100 distinct XML namespaces are rejected (see xml.namespaces.max in rome.properties)

## 0.2.6-SNAPSHOT

- add :allow-doctypes flag #16 @nitincodery

## 0.2.5

- switch from clj-http to babashka-http
- common parse function
- encoding/charset naming
- old functions are deprecated
- better handling of HTTP headers
- change license

## 28 Sep 2018
- type hints added

## 13 Aug 2018
- parsing functions fixed
- readme added
- released to Clojars

## 11 Aug 2018
- the project started
