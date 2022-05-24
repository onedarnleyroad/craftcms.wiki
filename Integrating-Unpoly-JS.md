While most of the below code is technically optional, these are the snippets that we have found worked well for our setup and intended use with Unpoly, which is:

- hijack & handle all in-site links by default
- preload links on hover
- ensure GA3/GTM tracking occurs
- refresh the page when build assets change
- fix Safari issues with srcset + injected markup
- provide simple way to load local HTML fragments into modal (without fetching over the wire)

To accomplish this, broadly these things need to happen:

- Configure Unpoly and define events to suit our needs
- Include the JS & CSS in our Vite bundle
- Inject our build version into Twig

***

## Step 1. Install Package

```bash
npm install unpoly --save
```

## Step 2. Add CSS

We must ensure that Unpoly's own CSS, plus our custom styles, are bundled into our final `app.css`.

Create the file `src/pcss/componments/unpoly.pcss` with the following (changing `colors.primary` to suit the design):

```css
up-progress-bar {
  background-color: theme('colors.primary');
}
```

Then inside `src/pcss/components/index.pcss` add the following:

```css
@import "unpoly/unpoly.min.css";
@import "unpoly.pcss";
```

## Step 3. Add JS

Create the folder `src/js/parts/unpoly/` and in it create 3 files:

**File 1: `src/js/parts/unpoly/index.js`:**

```js
import "unpoly";
import "./config";
import "./events";
```

**File 2: `src/js/parts/unpoly/config.js`:**

```js
/**
 * Array of CSS selectors to follow & preload (see below)
 * @type {string[]}
 */
const yesSelectors = ['a[href]'];

/**
 * Array of CSS selectors to NOT follow & preload (see below)
 * @type {string[]}
 */
const noSelectors = [
  'a[href*=actions]',
  'a[href*=admin]',
  'a[href*=search]',
  'a[href*=signup]',
];

/**
 * Tweak default navigation behavior
 * https://unpoly.com/navigation
 * @type {boolean}
 */
up.fragment.config.navigateOptions.focus = false;

/**
 * Automatically follow (most) internal links
 * https://unpoly.com/up.link.config#config.followSelectors
 * https://unpoly.com/up.link.config#config.noFollowSelectors
 */
up.link.config.followSelectors.push(...yesSelectors);
up.link.config.noFollowSelectors.push(...noSelectors);

/**
 * Automatically preload (most) internal links
 * https://unpoly.com/up.link.config#config.preloadSelectors
 * https://unpoly.com/up.link.config#config.noPreloadSelectors
 */
up.link.config.preloadSelectors.push(...yesSelectors);
up.link.config.noPreloadSelectors.push(...noSelectors);
```

**File 3: `src/js/parts/unpoly/events.js`:**

```js
/**
 * Refresh if our app version has changed
 */
const getVersionFromHtml = function(html) {
  try {
    const meta = html.querySelector('meta[name="X-App-Version"]');
    return meta.getAttribute('content');
  } catch(e) {
    up.log.warn('app:getVersionFromHtml', e.message);
    return '0.0.0:0';
  }
};

const currentVersion = getVersionFromHtml(document);
console.log('app:currentVersion', currentVersion);

// reload if new build version detected
up.on('up:fragment:loaded', (event) => {
  try {
    const parser = new DOMParser();
    const parsedHtml = parser.parseFromString(event.response.text, 'text/html');
    const responseVersion = getVersionFromHtml(parsedHtml);
    up.log.puts('app:responseVersion', responseVersion);
    if(responseVersion !== currentVersion) {
      throw new Error('New version detected: ' + responseVersion + ' !== ' + currentVersion);
    }
  } catch(e) {
    up.log.warn('app:versionMismatch', e.message);
    up.cache.clear();
    event.preventDefault();
    return event.request.loadPage();
  };
});

/**
 * @TODO device detection to limit scope?
 * Safari bug doesn't size srcset when loaded over ajax
 * https://www.debugcn.com/en/article/16843265.html
 * Also has an issue with video!
 */
up.on('up:fragment:inserted', (event, fragment) => {
  const els = fragment.querySelectorAll('img[srcset], video');
  if( ! els) {
    return;
  }
  els.forEach(function(el) {
    el.outerHTML = el.outerHTML;
  });
});

/**
 * Track GA3 & GTM pageviews
 */
up.on('up:layer:location:changed', (event) => {
  setTimeout((event) => {
    let pathname = event.location;
    let dataLayer = window.dataLayer = window.dataLayer || [];

    try {
      console.log('Track GA3 pageview: ' + pathname);
      gtag('set', 'page_path', pathname);
      gtag('event', 'page_view');
    } catch(e) {
      console.error('Track GA3 pageview error: ' + e.message);
    }

    try {
      console.log('Track GTM pageview: ' + pathname);
      dataLayer.push({
        'event': 'Pageview',
        'pagePath': pathname
      });
    } catch(e) {
      console.error('Track GTM pageview error: ' + e.message);
    }
  }, 0, event);
});

/**
 * support "inline" modals with `up-inlinemodal="targetSelector"`
 * https://groups.google.com/g/unpoly/c/8ysO_omY_-o/m/pefNf3Y-AgAJ
 * 
 * Usage:
 *   <button data-up="false" up-inlinemodal="#searchDiv" up-inlinemodal-options='{ "flavor" : "search" }'>...</button>
 */
up.on('click', '[up-inlinemodal]', function(event, link) {
  const selector = link.getAttribute('up-inlinemodal');
  const fragment = up.fragment.get(selector);
  const options = JSON.parse(link.getAttribute('up-inlinemodal-options')) || {};

  up.layer.open({
    document: fragment.outerHTML,
    mode: "modal",
    target: selector,
    ...options,
  });

  event.preventDefault();
});

```

Finally inside `src/js/app.js` include the following:

```
import "@js/parts/unpoly";
```

## Step 4. Add build version to twig

One option is to use the CSS hash as a a value to watch for changes:

```twig
{# Unpoly app version - see src/js/parts/unpoly/events.js #}
{% html at head %}
  <meta name="X-App-Version" content="{{ craft.vite.getCssHash("src/js/app.js") }}:{{ currentUser ? '1' : '0' }}" />
{% endhtml %}
```

Alternatively, we can use the `package.json` version as a more manual method for triggering a refresh.

To start with, modify the `scripts` section of `package.json` to the following:

```json
  "scripts": {
    "build-vite": "NODE_ENV=production vite build",
    "copy-version": "node -e \"const fs = require('fs'); const pkg = require ('./package.json'); fs.writeFile('./web/dist/VERSION', pkg.version, err => {});\"",
    "build": "npm run build-vite && npm run copy-version",
    "serve": "NODE_ENV=dev vite"
  }
```

This will, when `npm run build`, take the version number in `package.json` and write it to `./web/dist/VERSION`.

Then in Twig we use this code snippet instead of the one above:

```twig
{# Unpoly app version - see src/js/parts/unpoly/events.js #}
{% html at head %}
  <meta name="X-App-Version" content="{{ craft.vite.inline('@webroot/dist/VERSION') }}:{{ currentUser ? '1' : '0' }}" />
{% endhtml %}
```

## Step 5. Ensure our "Edit this page" is always refreshed

Inside `templates/_layouts/base.twig`, wrap the link in the following div:

```twig
<div up-id="cpEditUrl" up-hungry>
...
</div>
```