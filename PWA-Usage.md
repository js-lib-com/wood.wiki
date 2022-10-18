
- manifest.json
```json
{
    "name": "kids (a)cademy",
    "short_name": "kids (a)cademy",
    "icons": [
        {
            "src": "media/res-asset_app-icon-128.png",
            "sizes": "128x128",
            "type": "image/png"
        },
        {
            "src": "media/res-asset_app-icon-144.png",
            "sizes": "144x144",
            "type": "image/png"
        },
        {
            "src": "media/res-asset_app-icon-152.png",
            "sizes": "152x152",
            "type": "image/png"
        },
        {
            "src": "media/res-asset_app-icon-192.png",
            "sizes": "192x192",
            "type": "image/png",
            "purpose": "maskable any"
        },
        {
            "src": "media/res-asset_app-icon-256.png",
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

- ServiceWorker.js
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
