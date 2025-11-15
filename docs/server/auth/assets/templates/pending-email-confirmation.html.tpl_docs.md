# pending-email-confirmation.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/pending-email-confirmation.html.tpl`
- **Size**: 456 bytes
- **Language**: text
- **Lines**: 11

## Source Code

```text
{{ template "inc_header.html.tpl" . }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "pending-email-confirmation.template.title" }}</h4>
	<div class="p-3" role="alert">
		{{ tr "pending-email-confirmation.template.instructions" }}
	</div>
    <div class="text-center my-3">
		{{ tr "pending-email-confirmation.template.links" "signup" links.Signup "login" links.Login }}</a>
    </div>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 11 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

