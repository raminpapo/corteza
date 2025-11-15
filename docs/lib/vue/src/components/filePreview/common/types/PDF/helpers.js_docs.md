# helpers.js

## File Metadata
- **Path**: `lib/vue/src/components/filePreview/common/types/PDF/helpers.js`
- **Size**: 1,739 bytes
- **Language**: javascript
- **Lines**: 64

## Source Code

```javascript
/* eslint-disable @typescript-eslint/explicit-function-return-type */
/**
 * Represents a PDF's page + system metadata
 */
export class Page {
  constructor (params) {
    this.merge(params)
  }

  merge ({ index, page, loading, loaded, rendered, failed, node }) {
    this.index = index !== undefined ? index : this.index
    this.page = page !== undefined ? page : this.page
    this.loading = !!loading !== undefined ? loading : this.loading
    this.loaded = !!loaded !== undefined ? loaded : this.loaded
    this.rendered = !!rendered !== undefined ? rendered : this.rendered
    this.failed = !!failed !== undefined ? failed : this.failed
    this.node = node !== undefined ? node : this.node
  }
}

/**
 * Represents the document source
 */
export class Document {
  constructor (params) {
    this.merge(params)
  }

  merge ({ src, pdf, loading, loaded, failed, scale }) {
    this.src = src || this.src
    this.pdf = pdf || this.pdf
    this.loading = loading || this.loading
    this.loaded = loaded || this.loaded
    this.failed = failed || this.failed
    this.scale = scale || this.scale
  }
}

/**
 * Helper to generate a placeholder page node
 * @param {Object} labels Available labels
 * @returns {Node}
 */
export function makePlaceholder (labels) {
  const node = document.createElement('div')
  node.classList.add('loader')
  if (labels.pageLoading) {
    node.innerHTML = labels.pageLoading
  }
  return node
}

/**
 * Helper to generate a failed page node
 * @param {Object} labels Available labels
 */
export function makeFailedPage (labels) {
  const node = document.createElement('div')
  node.classList.add('failed')
  if (labels.pageLoadFailed) {
    node.innerHTML = labels.pageLoadFailed
  }
  return node
}

```



## Overview

eslint-disable @typescript-eslint/explicit-function-return-type */


This file contains 64 lines of javascript code.

## Detailed Analysis

**Exports**: Page, Document, makePlaceholder, makeFailedPage

**Functions**: makePlaceholder, makeFailedPage

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

