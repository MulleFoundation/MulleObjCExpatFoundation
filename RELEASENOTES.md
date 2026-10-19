## 0.21.0







* added MulleObjCXMLParser, a SAX-style incremental XML parser for feeds, HTML and arbitrary XML
* documented the optional MulleObjCXMLParserDelegate protocol callbacks for elements, character data and parse errors
* documented MulleObjCExpatParser conformance to MulleObjCXMLParserDelegate and its `_error` ivar
* clarified that the property list parser reports XML events through the shared delegate interface


feature: add generic XML parser and fix real number plist output

* new MulleObjCXMLParser class with MulleObjCXMLParserDelegate protocol for SAX-style XML parsing
* supports whole-document parsing via -parseData: as well as incremental/chunked parsing via -parseBytes:length:isFinal:
* add -abortParsing and delegate error reporting through -parser:parseErrorOccurred:
* property list XML printing now emits `<real>` for float values as well, not just double/long double




* centralize dependency imports via generic/import.h and include.h
* add MulleObjCExpatFoundation-standalone.m linkable stub
* reorganize API documentation index under asset/dox/api/toc






















* XML plist dates are now serialized in UTC (date formatter timezone set to GMT) for consistent ISO‑8601 timestamps
* Renamed loader reflection to dependency provider: MulleObjCLoader category/files replaced by MulleObjCDeps equivalents; reflect files & clib.json updated (**BREAKING**)





* new TOC.md providing navigation for project documentation








































* re-enable built of expat as static library

* fix missing +dependencies for NSPropertyListSerialization( MulleObjCExpatParser)














* adapt to changes in mulle-container






* update expat to `R_2_2_10.C`


* remove duplicate objc-loader.inc

* new mulle-sde project structure



* moved parser into its own **MulleObjCExpatParser** class for the new `NSPropertyListSerialization` plugin interface


* improved xml error reporting







* modernized to new mulle-test





* modernized project and tests again

* modernized mulle-sde cmake


* fix for mingw

* fix broken URL again :(

* fix broken URL

* converted to mulle-sde


* modernize

* fix CMakeLists.txt

* modernize CMakeLists.txt and CMakeDependencies.txt



* fix travis


### 0.20.11



* centralize dependency imports via generic/import.h and include.h
* add MulleObjCExpatFoundation-standalone.m linkable stub
* reorganize API documentation index under asset/dox/api/toc

### 0.20.10

Various small improvements
