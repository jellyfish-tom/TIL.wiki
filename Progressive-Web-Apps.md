[SOURCES]
- https://developers.google.com/web/progressive-web-apps/
- http://docs.pwabuilder.com/what/is/a/pwa/2018/02/03/pwa-min-requirements.html

Progressive Web Apps are user experiences that have the reach of the web, and are:

- Reliable - Load instantly and never show the downasaur (no network screen), even in uncertain network conditions.
- Fast - Respond quickly to user interactions with silky smooth animations and no janky scrolling.
- Engaging - Feel like a natural app on the device, with an immersive user experience.

Thanks to all that, they can have their icon on user home screen (mobile devices).

### Reliable

When launched from the user’s home screen, service workers enable a Progressive Web App to load instantly, regardless of the network state.

A service worker, written in JavaScript, is like a client-side proxy and puts you in control of the cache and how to respond to resource requests. By pre-caching key resources you can eliminate the dependence on the network, ensuring an instant and reliable experience for your users.

### Fast

Well, fast means fast. Nothing much to it - they load from home screen, may be cached and works offline.

### Engaging

Progressive Web Apps are installable and live on the user's home screen, without the need for an app store. They offer an ***immersive full screen experience*** with help from a ***web app manifest file*** and can even re-engage users with ***web push notifications.***

The Web App Manifest allows you to control how your app appears and how it's launched. You can specify home screen icons, the page to load when the app is launched, screen orientation, and even whether or not to show the browser chrome.

### PWA Checklist

- served via HTTPS
- designed in a responsive manner (for various devices)
- offline enabled
- implements `manifest.json` file
- works fast even in slow network enviroment
- has unique URL for each page (is deep-linkable)