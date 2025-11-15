# script.js

## File Metadata
- **Path**: `server/auth/assets/public/script.js`
- **Size**: 414 bytes
- **Language**: javascript
- **Lines**: 18

## Source Code

```javascript
$(function () {
  $('.toast').toast('show');

  $('form').not('do-not-disable-buttons-on-submit').on('submit', function() {
    let form = this
    setTimeout(function() {
      $('button, input[type=submit]', form)
      .not('do-not-disable-on-submit')
      .attr('disabled', true)
    }, 50)
  })

  $('input.mfa-code-mask').mask('000 000')

  $('#avatar').change(function () {
    $('form').submit();
  })
})

```



## Overview

This is a javascript file.

This file contains 18 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

