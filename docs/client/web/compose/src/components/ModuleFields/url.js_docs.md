# url.js

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/url.js`
- **Size**: 1,188 bytes
- **Language**: javascript
- **Lines**: 71

## Source Code

```javascript
/**
 * Processes a given URL and returns a URL object
 * @param {String} url URL to process
 * @returns {URL}
 */
function makeURL (url) {
  if (!(/^http(s)?:\/\//.test(url))) {
    url = 'https://' + url
  }
  return new URL(url)
}

/**
 * Removes URL's fragment
 * @param {String} url URL to process
 * @returns {String}
 */
export function trimUrlFragment (url) {
  if (!url) {
    return url
  }

  url = makeURL(url)
  url.hash = ''
  return url.toString()
}

/**
 * Removes URL's query
 * @param {String} url URL to process
 * @returns {String}
 */
export function trimUrlQuery (url) {
  if (!url) {
    return url
  }

  url = makeURL(url)
  url.search = ''
  return url.toString()
}

/**
 * Removes URL's path
 * @param {String} url URL to process
 * @returns {String}
 */
export function trimUrlPath (url) {
  if (!url) {
    return url
  }

  url = makeURL(url)
  url.pathname = ''
  return url.toString()
}

/**
 * Assures that the given URL will provide a https schema
 * @param {String} url URL to process
 * @returns {String}
 */
export function onlySecureUrl (url) {
  if (!url) {
    return url
  }

  url = makeURL(url)
  url.protocol = 'https'
  return url.toString()
}

```



## Overview



This file contains 71 lines of javascript code.

## Detailed Analysis

**Exports**: trimUrlFragment, trimUrlQuery, trimUrlPath, onlySecureUrl

**Functions**: makeURL, trimUrlFragment, trimUrlQuery, trimUrlPath, onlySecureUrl

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

