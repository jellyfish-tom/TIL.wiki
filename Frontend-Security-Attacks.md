[SOURCES]

- https://dev.to/tinymce/7-common-front-end-security-attacks-372p


The seven common front-end attacks:
1. [Cross-site scripting (XSS)](https://www.tiny.cloud/docs/tinymce/6/security/#cross-site-scripting-xss?utm_campaign=devrel_devto_tiny&utm_source=devto&utm_medium=blog):
It is a type of attack that injects malicious client-side code. For example, an attacker could input JavaScript that steals user cookies into a comment form that doesn't sanitize entries. When victims load the compromised page, the script executes to give the attacker access to user accounts.

2. [Dependency risks](https://www.tiny.cloud/docs/tinymce/6/security/#keeping-dependencies-up-to-date?utm_campaign=devrel_devto_tiny&utm_source=devto&utm_medium=blog):
Front-end apps rely on many third-party libraries and components. If these have vulnerabilities, they undermine the whole app. Using outdated dependencies with known issues is a common developer oversight.

3. [Cross-site request forgery (CSRF)](https://owasp.org/www-community/attacks/csrf):
These force victims to execute unwanted actions in an app they're logged into. For example, an attacker could trick users with a disguised link that quietly transfers funds from their account using their stored credentials.

4. [Clickjacking](https://owasp.org/www-community/attacks/Clickjacking):
Uses transparent overlays on a trusted page to trick users into clicking on something different than they perceive. For example, an attacker could overlay a transfer funds button or a cat video's play button.

5. [CDN tampering](https://www.alibabacloud.com/blog/a-guide-to-cdn-security-protection-managing-tampering-attacks-and-content_596261):
If libraries are loaded from external [CDNs](https://www.tiny.cloud/docs/tinymce/6/webcomponent-cloud?utm_campaign=devrel_devto_tiny&utm_source=devto&utm_medium=blog), attackers could modify them there to inject malicious code that then gets downloaded by app users.

6. [HTTPS downgrades](https://auth0.com/blog/preventing-https-downgrade-attacks/):
Stripping away HTTPS encryption facilitates spying on user traffic. Attackers exploit bugs or lack of HSTS headers to downgrade HTTP requests to plain unprotected HTTP.

7. [Man-in-the-middle attacks](https://csrc.nist.gov/glossary/term/man_in_the_middle_attack):
The attacker secretly relays and possibly alters the way two parties believe they are communicating. This enables spying and spreading of false information between victims.