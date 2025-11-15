# user.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/markbates/goth/user.go`
- **Size**: 705 bytes
- **Language**: go
- **Lines**: 31

## Source Code

```go
package goth

import (
	"encoding/gob"
	"time"
)

func init() {
	gob.Register(User{})
}

// User contains the information common amongst most OAuth and OAuth2 providers.
// All of the "raw" datafrom the provider can be found in the `RawData` field.
type User struct {
	RawData           map[string]interface{}
	Provider          string
	Email             string
	Name              string
	FirstName         string
	LastName          string
	NickName          string
	Description       string
	UserID            string
	AvatarURL         string
	Location          string
	AccessToken       string
	AccessTokenSecret string
	RefreshToken      string
	ExpiresAt         time.Time
	IDToken           string
}

```



## Overview

This is a go file.

This file contains 31 lines of go code.

## Detailed Analysis

**Types**: User

**Functions**: init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

