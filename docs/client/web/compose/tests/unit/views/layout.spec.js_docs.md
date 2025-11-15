# layout.spec.js

## File Metadata
- **Path**: `client/web/compose/tests/unit/views/layout.spec.js`
- **Size**: 827 bytes
- **Language**: javascript
- **Lines**: 40

## Source Code

```javascript
/* eslint-disable no-unused-expressions */
/* eslint-disable no-unused-vars */
import { expect } from 'chai'
import sinon from 'sinon'
import Layout from 'corteza-webapp-compose/src/views/Layout'
import { shallowMount } from 'corteza-webapp-compose/tests/lib/helpers'
import fp from 'flush-promises'

describe('/views/Layout.vue', () => {
  afterEach(() => {
    sinon.restore()
  })

  let $auth, $Settings

  beforeEach(() => {
    $auth = {
      user: {},
    }

    $Settings = {
      get: () => ({}),
      attachment: () => '',
    }
  })

  const mountLayout = (opt) => shallowMount(Layout, {
    mocks: { $auth, $Settings },
    ...opt,
  })

  describe('Init', () => {
    it('It renders', async () => {
      const wrapper = mountLayout()

      await fp()
      expect(wrapper.find('div')).to.exist
    })
  })
})

```



## Overview

eslint-disable no-unused-expressions */
eslint-disable no-unused-vars */

This file contains 40 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

