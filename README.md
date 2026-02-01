# 100-days-challenge-day-36-Open-Redirect-Vulnerabilities

Open Redirect Vulnerabilities were abused for phishing attacks.

Open redirect vulnerabilities occur when a web application redirects users to a URL specified by untrusted input without proper validation. 

Attackers exploit this flaw to disguise malicious phishing links as trusted, legitimate domains — increasing the success rate of social engineering attacks.

 How Attackers Exploit Open Redirects
 
1.	Identify endpoints that accept a url, next, redirect, or return parameter.
   
2.	Craft a malicious external link inside a trusted domain.
   
3.	Send the disguised link to victims via email, SMS, or social media.
   
4.	Victims click the link, trust the domain, and are silently redirected to a phishing site.
   
 Impact
 
•	Credential theft (login pages, email, banking portals)

•	Malware distribution

•	Bypass of security filters and URL scanners

•	Damage to brand reputation and user trust

Example Payload

https://trusted-site.com/login?redirect=https://evil-phishing-site.com

 Mitigation Techniques
 
•	Validate and whitelist allowed redirect destinations

•	Use relative paths instead of full URLs

•	Encode and sanitize user-controlled input

•	Log and monitor redirect activity

•	Implement Content Security Policy (CSP) where applicable

#CyberSecurity

#WebSecurity

#OpenRedirect

#Phishing

#BugBounty 

#OWASP

#AppSec

#VAPT

Academy: SKILLSUPRISE

Mentor:Manojkumar Koravangi
