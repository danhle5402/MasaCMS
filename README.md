**Summary**

An Open Redirect vulnerability was identified in [Application Name] due to improper handling of scheme-relative URLs (//). The application incorrectly interprets paths beginning with double slashes as internal paths, leading to unintended redirection to external domains.

**Details**

The application does not properly validate redirect targets when processing URLs that begin with double slashes (//).
In browsers, URLs starting with // are interpreted as scheme-relative URLs, meaning the browser automatically prepends the current protocol (http or https). As a result, an attacker can craft a malicious URL that appears to reference the legitimate domain but redirects users to an external attacker-controlled domain.
Vulnerable Example: http://localhost:8080//evil.com/test
The browser interprets: http:///evil.com/test

**PoC**

Access the following URL:
http://localhost:8080//evil.com/test
<img width="1636" height="1045" alt="image" src="https://github.com/user-attachments/assets/44fe6803-3670-473f-afb6-27abe500d2e4" />
Observe that the browser redirects to:
http:///evil.com/test
<img width="1492" height="697" alt="image" src="https://github.com/user-attachments/assets/9b494ecd-a7ba-417a-93f7-29cc84400e48" />
This confirms external redirection is possible.

**Impact**

This vulnerability can be exploited to:
Conduct phishing attacks using a trusted domain
Bypass URL validation logic
Trick users into believing they are navigating within the legitimate site
Potentially assist in OAuth token leakage in specific flows
