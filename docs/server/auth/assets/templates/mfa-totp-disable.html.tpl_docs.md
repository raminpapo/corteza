# mfa-totp-disable.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/mfa-totp-disable.html.tpl`
- **Size**: 1,018 bytes
- **Language**: text
- **Lines**: 44

## Source Code

```text
{{ template "inc_header.html.tpl"  set . "hideNav" true }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "mfa-totp-disable.template.title" }}</h4>

	<form
		class="p-3"
		method="POST"
		action="{{ links.MfaTotpDisable }}"
	>
		{{ tr "mfa-totp-disable.template.instructions" }}

		{{ if .form.error }}
		<div class="pt-3 text-danger font-weight-bold" role="alert">
			{{ .form.error }}
		</div>
		{{ end }}

		{{ .csrfField }}
		<div class="input-group my-3">
			<input
				type="text"
				required
				class="form-control lg text-center mfa-code-mask"
				name="code"
				maxlength="6"
				minlength="6"
				aria-required="true"
				placeholder="000 000"
				autocomplete="off"
				style="letter-spacing:5px;font-size:20px;"
				aria-label="Code">
		</div>

		<button
			class="btn btn-primary btn-block btn-lg"
			name="keep-session"
			value="true"
			type="submit"
		>
			{{ tr "mfa-totp-disable.template.button.remove" }}
		</button>
	</form>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 44 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

