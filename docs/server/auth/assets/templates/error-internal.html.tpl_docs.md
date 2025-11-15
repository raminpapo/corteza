# error-internal.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/error-internal.html.tpl`
- **Size**: 284 bytes
- **Language**: text
- **Lines**: 8

## Source Code

```text
{{ template "inc_header.html.tpl" . }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "error-internal.template.title" }}</h4>
	<div class="text-danger mb-4 font-weight-bold p-3" role="alert">
		{{ .error }}
	</div>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 8 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

