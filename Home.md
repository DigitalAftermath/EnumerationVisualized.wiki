# Enumeration Mindmap
Below is a high level mindmap outlining common enumeration utilities to the respective services. The purpose of this document is to inspire/streamline the enumeration process and aid as an introductory means for users new to the pentesting realm.

![](https://github.com/DigitalAftermath/EnumerationVisualized/blob/master/enumeration-mind-map.png?raw=true)

## HTTP/S Services
**CeWL** - CeWL creates customer wordlists based on a specific URL by crawling the web page and picking relevant words. This can be utilized to assist in bruteforcing web page logins.

**Example Syntax:**

If http:

> http://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> https://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"

