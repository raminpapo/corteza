# logout.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/logout.html.tpl`
- **Size**: 494 bytes
- **Language**: text
- **Lines**: 24

## Source Code

```text
{{ template "inc_header.html.tpl" . }}
<div class="card-body">
	<form>
		{{ if .form.error }}
		<div
			data-test-id="error"
			class="text-danger font-weight-bold"
			role="alert"
		>
			{{ .form.error }}
		</div>
		{{ else }}
		<div class="text-dark font-weight-bold" role="primary">
			{{ tr "logout.template.log-out" }}
		</div>
		{{ end }}

		<div class="text-center my-3">
			{{ tr "logout.template.log-in" "link" .link }}
		</div>

	</form>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 24 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

