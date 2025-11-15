# reset-password.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/reset-password.html.tpl`
- **Size**: 1,554 bytes
- **Language**: text
- **Lines**: 56

## Source Code

```text
{{ template "inc_header.html.tpl" . }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "reset-password.template.title" }}</h4>
	<form
		method="POST"
		action="{{ links.ResetPassword }}"
		class="p-3"
	>
		{{ .csrfField }}
		{{ if .form.error }}
		<div class="text-danger font-weight-bold p-3" role="alert">
			{{ .form.error }}
		</div>
		{{ end }}
		<div class="mb-3">
			<label>
                {{ tr "reset-password.template.form.email.label" }}
            </label>
			<input
				data-test-id="input-email"
				type="email"
				class="form-control"
				name="email"
				readonly
				placeholder="{{ tr "reset-password.template.form.email.placeholder" }}"
				value="{{ .user.Email }}"
				aria-label="{{ tr "reset-password.template.form.emaillabel" }}"
			>
		</div>
		<div class="mb-3">
            <label>
                {{ tr "reset-password.template.form.new-password.label" }}
            </label>
			<input
				data-test-id="input-new-password"
				type="password"
				required
				class="form-control"
				name="password"
				autocomplete="new-password"
				placeholder="{{ tr "reset-password.template.form.new-password.placeholder" }}"
				aria-label="{{ tr "reset-password.template.form.new-passwordlabel" }}"
			>
		</div>
		<div class="text-right">
			<button
				data-test-id="button-change-password"
				class="btn btn-primary btn-block btn-lg"
				type="submit"
			>
				{{ tr "reset-password.template.form.buttons.change-password" }}
			</button>
		</div>
	</form>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 56 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

