## HTTP/S Services
**CeWL** - CeWL creates customer wordlists based on a specific URL by crawling the web page and picking relevant words. This can be utilized to assist in bruteforcing web page logins.

**Example Syntax:**

If http:

> http://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> https://_[IP]_:_[PORT]_/ -m 6, "http,https,ssl,soap,http-proxy,http-alt"


***


**wafw00f** - Wafw00f identifies if a particular web address is behind a web application firewall.

**Example Syntax:**

If http:

> wafw00f http://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"

If https:

> wafw00f https://_[IP]_:_[PORT]_, "http,https,ssl,soap,http-proxy,http-alt"

***

**w3m** - w3m can be utilized to quickly grab the robots.txt from a website.

**Example Syntax:**

> w3m -dump _[IP]_/robots.txt


***


