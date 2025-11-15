# password-reset-requested.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/password-reset-requested.html.tpl`
- **Size**: 499 bytes
- **Language**: text
- **Lines**: 15

## Source Code

```text
{{ template "inc_header.html.tpl" . }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "password-reset-requested.template.title" }}</h4>
	<div
		data-test-id="div-reset-instructions"
		class="p-3"
		role="alert"
	>
	    {{ tr "password-reset-requested.template.instructions" }}
	</div>
    <div class="text-center my-3">
		{{ tr "password-reset-requested.template.links" "signup" links.Signup "login" links.Login }}</a>
    </div>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 15 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

