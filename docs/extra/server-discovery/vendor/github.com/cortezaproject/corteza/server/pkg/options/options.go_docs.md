# options.go

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/cortezaproject/corteza/server/pkg/options/options.go`
- **Size**: 1,572 bytes
- **Language**: go
- **Lines**: 67

## Source Code

```go
package options

type (
	Options struct {
		Environment EnvironmentOpt
		ActionLog   ActionLogOpt
		SMTP        SMTPOpt
		Auth        AuthOpt
		HTTPClient  HTTPClientOpt
		DB          DBOpt
		Template    TemplateOpt
		Upgrade     UpgradeOpt
		Provision   ProvisionOpt
		Sentry      SentryOpt
		ObjStore    ObjectStoreOpt
		Corredor    CorredorOpt
		Monitor     MonitorOpt
		WaitFor     WaitForOpt
		HTTPServer  HttpServerOpt
		Websocket   WebsocketOpt
		Eventbus    EventbusOpt
		Messagebus  MessagebusOpt
		Federation  FederationOpt
		SCIM        SCIMOpt
		Workflow    WorkflowOpt
		RBAC        RbacOpt
		Locale      LocaleOpt
		Limit       LimitOpt
		Discovery   DiscoveryOpt
		Apigw       ApigwOpt
		Attachment  AttachmentOpt
		Webapp      WebappOpt
	}
)

func Init() *Options {
	return &Options{
		Environment: *Environment(),
		ActionLog:   *ActionLog(),
		Auth:        *Auth(),
		SMTP:        *SMTP(),
		HTTPClient:  *HTTPClient(),
		DB:          *DB(),
		Template:    *Template(),
		Upgrade:     *Upgrade(),
		Provision:   *Provision(),
		Sentry:      *Sentry(),
		ObjStore:    *ObjectStore(),
		Corredor:    *Corredor(),
		Monitor:     *Monitor(),
		WaitFor:     *WaitFor(),
		HTTPServer:  *HttpServer(),
		Websocket:   *Websocket(),
		Eventbus:    *Eventbus(),
		Messagebus:  *Messagebus(),
		Federation:  *Federation(),
		SCIM:        *SCIM(),
		Workflow:    *Workflow(),
		RBAC:        *Rbac(),
		Locale:      *Locale(),
		Limit:       *Limit(),
		Discovery:   *Discovery(),
		Apigw:       *Apigw(),
		Attachment:  *Attachment(),
		Webapp:      *Webapp(),
	}
}

```



## Overview

This is a go file.

This file contains 67 lines of go code.

## Detailed Analysis

**Functions**: Init

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

