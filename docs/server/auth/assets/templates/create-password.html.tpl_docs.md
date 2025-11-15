# create-password.html.tpl

## File Metadata
- **Path**: `server/auth/assets/templates/create-password.html.tpl`
- **Size**: 1,531 bytes
- **Language**: text
- **Lines**: 59

## Source Code

```text
{{ template "inc_header.html.tpl" set . "activeNav" "security" }}
<div class="card-body p-0">
	<h4 class="mb-0 p-3 border-bottom">{{ tr "create-password.template.title" }}</h4>
	<form
		method="POST"
		action="{{ links.CreatePassword }}"
		class="p-3"
	>
		{{ .csrfField }}
		{{ if .form.error }}
		<div
			data-test-id="error"
			class="text-danger font-weight-bold mb-3"
			role="alert"
		>
			{{ .form.error }}
		</div>
		{{ end }}
		<div class="mb-3">
		    <label>
                {{ tr "create-password.template.form.email.label" }}
            </label>
			<input
				data-test-id="input-email"
				type="email"
				class="form-control"
				name="email"
				readonly
				value="{{ .user.Email }}"
				aria-label="{{ tr "create-password.template.form.email.label" }}"
			>
		</div>
		<div class="mb-3">
            <label>
                {{ tr "create-password.template.form.password.label" }}
            </label>
			<input
				data-test-id="input-password"
				type="password"
				required
				class="form-control"
				name="password"
				autocomplete="password"
				placeholder="{{ tr "create-password.template.form.password.placeholder" }}"
				aria-label="{{ tr "create-password.template.form.password.label" }}"
			>
		</div>
		<div class="text-right">
			<button
				data-test-id="button-create-password"
				class="btn btn-primary btn-block btn-lg"
				type="submit"
			>
				{{ tr "create-password.template.form.button.create-password" }}
			</button>
		</div>
	</form>
</div>
{{ template "inc_footer.html.tpl" . }}

```



## Overview

This is a text file.

This file contains 59 lines of text code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

