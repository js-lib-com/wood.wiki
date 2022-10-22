In order to convert a classic web application into [PWA](https://en.wikipedia.org/wiki/Progressive_web_app) - Progressive Web Application - one needs to:
- create [icons](#icons) with various sizes,
- create PWA [manifest](#manifest-file) file,
- include PWA service [loader](#service-loader) script,
- include PWA service [worker](#service-worker) script.

## Icons
It seems mandatory to have application icon with multiple size variants. [WOOD tools](https://github.com/js-lib-com/wood-tasks/wiki/Create-Icons) have command to resize a base application icon to required size variants. Here are recommended sizes: 128, 144, 152, 192, 256.

Application icons are declared into [manifest file](#manifest-file). Developer should keep in sync the actual created icon size variants with icons declared in manifest.

See [manifest icons](https://developer.mozilla.org/en-US/docs/Web/Manifest/icons) for details.

## Manifest File

## Service Loader
Service loader script takes care to register [service worker](#service-worker); it should be declared into [project scripts](Project-Descriptor#script-descriptors), usually embedded.

```xml
<project>
	<script src="loader.js" embedded="true" />
</project>
```

## Service Worker

## Sample Files

- manifest.json
```json
{
    "name": "kids (a)cademy",
    "short_name": "kids (a)cademy",
    "icons": [
        {
            "src": "@image/app-icon-128",
            "sizes": "128x128",
            "type": "image/png"
        },
        {
            "src": "@image/app-icon-144",
            "sizes": "144x144",
            "type": "image/png"
        },
        {
            "src": "@image/app-icon-152",
            "sizes": "152x152",
            "type": "image/png"
        },
        {
            "src": "@image/app-icon-192",
            "sizes": "192x192",
            "type": "image/png",
            "purpose": "maskable any"
        },
        {
            "src": "@image/app-icon-256",
            "sizes": "256x256",
            "type": "image/png"
        }
    ],
    "lang": "en-US",
    "start_url": "/apps/site/index.htm",
    "display": "fullscreen",
    "background_color": "white",
    "theme_color": "white"
}
```

- worker.js
```javascript
var cacheName = 'fables-store';
var filesToCache = [
    '/apps/fables/about.htm',
    '/apps/fables/catalog.htm',
    '/apps/fables/index.htm',
    '/apps/fables/legal.htm',
    '/apps/fables/mobile.htm',
    '/apps/fables/play.htm'
];

/* Start the service worker and cache all of the app's content */
self.addEventListener('install', error => {
	error.waitUntil(caches.open(cacheName).then(cache => cache.addAll(filesToCache)))
});

/* Serve cached content when offline */
self.addEventListener('fetch', error => {
	error.respondWith(caches.match(error.request).then(response => response || fetch(error.request)))
});
```

### Service Loader
```javascript
if ('serviceWorker' in navigator) {
    navigator.serviceWorker
        .register('/ngo/worker.js', { scope: '/ngo/' })
        .then(registration => console.log('Service worker registration succeeded: ', registration))
        .catch(error => console.log('Service worker registration failed: ', error));
} else {
    console.log('Service workers are not supported.');
}
```
