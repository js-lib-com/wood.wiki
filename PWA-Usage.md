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
Manifest file is a JSON file providing information about a web application, necessary for the web app to be downloaded and used similarly to a native app.

Default file location is _manifest.json_ but can be configured in [project-descriptor](Project-Descriptor#pwa-manifest). 

- project.xml
```xml
<project>
	<manifest>asset/manifest.json</manifest>
</project>
```

There is also a working [sample](#manifest-sample) file that can be used as template on new projects. Beside application [icons](#icons), there are couple options a developer may want to customize. See [manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) description.

## Service Loader
Service loader script takes care to register [service worker](#service-worker); it should be declared into [project scripts](Project-Descriptor#script-descriptors), usually embedded.

```xml
<project>
	<script src="loader.js" embedded="true" />
</project>
```

See service loader [sample](#loader-sample) file.

## Service Worker

See service worker [sample](#worker-sample) file.

## Sample Files
To facilitate PWA files integration is recommended to declare two global string variables, perhaps in a separated variable definition file named _pwa.xml_.

- asset/pwa.xml
```xml
<string>
	<pwa-name>Kids Fables</pwa-name>
	<pwa-context>/apps/fables</pwa-context>
</string>
```

Note that, for _pwa-context_, leading path separator is mandatory.

### Manifest Sample
This manifest file is a working example, usable as its is on small projects. It requires only keeping in sync [icons](#icons) property with the size variants of application icon.

Anyway, there are some properties a developer may want to customize, depending on specific use case. See [manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest) online documentation.

- manifest.json
```json
{
    "name": "@string/pwa-name",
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
    "start_url": "@string/pwa-context/@layout/index",
    "display": "fullscreen",
    "background_color": "white",
    "theme_color": "white"
}
```

### Loader Sample
This script file does not require customization but file location should be consistent with that declared on project descriptor, see [service loader](#service-loader) description.

- loader.js
```javascript
if ('serviceWorker' in navigator) {
    navigator.serviceWorker
        .register('@string/pwa-context/worker.js', { scope: '@string/pwa-context/' })
        .then(registration => console.log('Service worker registration succeeded: ', registration))
        .catch(error => console.log('Service worker registration failed: ', error));
} else {
    console.log('Service workers are not supported.');
}
```

### Worker Sample
For service worker developer needs to update and keep in sync the list of files to cache.

- worker.js
```javascript
var cacheName = '@string/pwa-name';
var filesToCache = [
    '@string/pwa-context/@layout/about',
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
