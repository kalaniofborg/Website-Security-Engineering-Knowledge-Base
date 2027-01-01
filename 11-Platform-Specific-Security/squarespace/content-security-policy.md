// Content Security Policy

CSP meta tag (Code Injection) - Requires a Core, Plus, or Advanced plan (Code Injection isn't available on Basic)

Go to Website → Pages → Custom Code → Code Injection and add a <meta> tag to the Header field. ⁠ A working starting point (from the Squarespace forum):

<meta http-equiv="Content-Security-Policy" content="default-src 'self' 'unsafe-inline' 'unsafe-eval' data: blob: *.squarespace.com *.squarespace-cdn.com *.squarewebsites.com *.google.com *.google-analytics.com *.googleapis.com *.gstatic.com *.googletagmanager.com *.doubleclick.net *.typekit.net *.youtube.com *.jquery.com https://youtu.be">

Limitations:
You must include 'unsafe-inline' and 'unsafe-eval' or the editor and site layout break. ⁠
Meta tags cannot use frame-ancestors, sandbox, report-uri, or Content-Security-Policy-Report-Only. ⁠
You need to whitelist every third-party domain you use (check browser console for blocked resources and add them). ⁠
