## HTTP/S Services
**CeWL** - CeWL creates customer wordlists based on a specific URL by crawling the web page and picking relevant words. This can be utilized to assist in bruteforcing web page logins.

**Example Syntax:**

If http:

> http://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> https://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"


***


**wafw00f** - Wafw00f simply identifies if a particular web address is behind a web application firewall.

**Example Syntax:**

If http:

> wafw00f http://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> wafw00f https://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"