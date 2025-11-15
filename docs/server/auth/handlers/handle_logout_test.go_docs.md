# handle_logout_test.go

## File Metadata
- **Path**: `server/auth/handlers/handle_logout_test.go`
- **Size**: 1,296 bytes
- **Language**: go
- **Lines**: 48

## Source Code

```go
package handlers

import (
	"net/http"
	"net/url"
	"testing"

	"github.com/cortezaproject/corteza/server/auth/request"
	"github.com/cortezaproject/corteza/server/auth/settings"
	"github.com/cortezaproject/corteza/server/system/service"
	"github.com/cortezaproject/corteza/server/system/types"
	"github.com/stretchr/testify/require"
)

func Test_logoutProc(t *testing.T) {
	var (
		user = makeMockUser()

		req = &http.Request{}

		authService  authService
		authHandlers *AuthHandlers
		authReq      *request.AuthReq

		authSettings = &settings.Settings{}

		rq = require.New(t)
	)

	service.CurrentSettings = &types.AppSettings{}
	service.CurrentSettings.Auth.Internal.Enabled = true

	authService = &authServiceMocked{}
	authHandlers = prepareClientAuthHandlers(authService, authSettings)
	authReq = prepareClientAuthReq(authHandlers, req, user)

	req.PostForm = url.Values{}
	req.PostForm.Add("back", "\"><script>alert(origin)</script><\"")
	authReq.Session.Values = map[interface{}]interface{}{"key": url.Values{"key": []string{"value"}}}

	err := authHandlers.logoutProc(authReq)
	rq.NoError(err)
	rq.Empty(authReq.Session.Values)
	rq.Empty(authReq.AuthUser)
	rq.Empty(authReq.Client)
	rq.Equal("//scriptalert(origin)/script", authReq.Data["link"])
	rq.Equal(TmplLogout, authReq.Template)
}

```



## Overview

This is a go file.

This file contains 48 lines of go code.

## Detailed Analysis

**Functions**: Test_logoutProc

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

