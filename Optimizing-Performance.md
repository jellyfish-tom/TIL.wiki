### User Agent Detection (browser sniffing)

It is usually done as follows:

- All browsers add a JavaScript property on the global window object called navigator and this object contains a userAgent string property.
- If we are using Chrome, then the following should return true: (navigator.userAgent.indexOf("chrome") !== -1).
- However, under the Internet Explorer section on MDN, we just get Internet Explorer. IE doesn’t put its name in the BrowserName/VersionNumber format.
Luckily, Internet Explorer provides its own native detection in the form of Conditional Comments.
This means that adding the following in our HTML should suffice:
````CSS
<!--[if lt IE 9]>
  <style>
    input {
      display: block;
    }
  </style>
<![endif]-->
````