# config.example.js

## File Metadata
- **Path**: `client/web/compose/public/config.example.js`
- **Size**: 837 bytes
- **Language**: javascript
- **Lines**: 18

## Source Code

```javascript
// Corteza API location
window.CortezaAPI = 'https://api.cortezaproject.your-domain.tld';

// CortezaAuth can be autoconfigured by replacing /api with /auth in CortezaAPI
// or by appending /auth to the end of CortezaAPI string
// When this is not possible and your configuration is more exotic you can set it
// explicitly:
// window.CortezaAuth = 'https://api.cortezaproject.your-domain.tld/auth';

// Configure CortezaWebapp when your web applications are not placed on the root.
// This is autoconfigured from the value of <base> tag href attribute in most cases.
// window.CortezaWebapp = 'https://cortezaproject.your-domain.tld';


// Set to true to enable i18next-pseudo
// Used to test translation string in a development environment
// Even if set to true, it will be disabled in production
window.i18nPseudoModeEnabled = false

```



## Overview

Corteza API location

This file contains 18 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

