# go-apperr

[![Go Report Card](https://goreportcard.com/badge/github.com/pannpers/go-apperr)](https://goreportcard.com/report/github.com/pannpers/go-apperr)
[![GoDoc](https://godoc.org/github.com/pannpers/go-apperr?status.svg)](https://godoc.org/github.com/pannpers/go-apperr)
[![Build Status](https://github.com/pannpers/go-apperr/workflows/test/badge.svg)](https://github.com/pannpers/go-apperr/actions)
[![Coverage Status](https://coveralls.io/repos/github/pannpers/go-apperr/badge.svg?branch=main)](https://coveralls.io/github/pannpers/go-apperr?branch=main)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A comprehensive Go error handling library with gRPC/Connect-RPC status codes, structured logging, and automatic stack trace capture. go-apperr provides a clean, consistent way to handle errors across your Go applications.

## Features

- **Status Code Compatibility**: Full support for gRPC and Connect-RPC status codes
- **Structured Logging**: Built-in integration with `log/slog` for structured error logging
- **Stack Trace Capture**: Configurable automatic stack trace capture for debugging
- **Error Chaining**: Support for error wrapping and unwrapping with `errors.Is` and `errors.As`
- **Connect-RPC Integration**: Optional interceptor for Connect-RPC services
- **Type Safety**: Strongly typed error codes and comprehensive error classification
- **Performance**: Minimal overhead with configurable features

## Requirements

- Go 1.27 or later

## Installation

To install go-apperr, use `go get`:

```bash
go get github.com/pannpers/go-apperr
```

This will make the following packages available:

```
github.com/pannpers/go-apperr/apperr          # Core error handling
github.com/pannpers/go-apperr/apperr/codes    # Status codes
github.com/pannpers/go-apperr/apperr/connect    # Connect-RPC integration for connect-go v1 (optional)
github.com/pannpers/go-apperr/apperr/connectv2  # Connect-RPC integration for connect-go v2 (optional)
```

## Quick Start

### Basic Error Creation

```go
package main

import (
    "errors"
    "log/slog"

    "github.com/pannpers/go-apperr/apperr"
    "github.com/pannpers/go-apperr/apperr/codes"
)

func main() {
    // Create a new error with status code
    err := apperr.New(codes.InvalidArgument, "user ID cannot be empty")

    // Wrap an existing error
    dbErr := errors.New("connection failed")
    err = apperr.Wrap(dbErr, codes.Internal, "failed to get user",
        slog.String("user_id", "123"))

    // Check error type
    if errors.Is(err, apperr.ErrInvalidArgument) {
        // Handle invalid argument error
    }
}
```

### Error Comparison

```go
// Use predefined error variables for semantic comparison
if errors.Is(err, apperr.ErrNotFound) {
    // Handle not found error
}

if errors.Is(err, apperr.ErrInternal) {
    // Handle internal server error
}

// Check if error is a server error (5xx)
var appErr *apperr.AppErr
if errors.As(err, &appErr) {
    if appErr.Code.IsServerError() {
        // This is a server error that should be logged
    }
}
```

### Reasons

When a code is not specific enough, give the error a machine-readable reason with `apperr.WithReason`. A reason follows the `reason` of `google.rpc.ErrorInfo` ([AIP-193](https://google.aip.dev/193)): a constant in `UPPER_SNAKE_CASE` that identifies the cause, unique within the service.

```go
// Declare the comparison target once
var ErrListingExpired = apperr.New(codes.FailedPrecondition, "listing has expired",
    apperr.WithReason("LISTING_EXPIRED"))

// Create or wrap an error with the reason
err := apperr.Wrap(dbErr, codes.FailedPrecondition, "cannot issue",
    apperr.WithReason("LISTING_EXPIRED"))

errors.Is(err, ErrListingExpired)            // true: same reason
errors.Is(err, apperr.ErrFailedPrecondition) // true: a target without a reason matches by code
```

- A target with a reason matches only errors with the same reason, whatever their codes.
- `Wrap` keeps the wrapped error's reason. Like `errors.Is` itself, the match looks along the whole chain, so an error whose wrapper adds another reason matches both.
- The reason is logged as `attrs.reason`. It is not part of the error message, and the Connect integration does not send it to clients.

### Structured Logging

```go
import "log/slog"

// AppErr implements slog.LogValuer for structured logging
logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
logger.Error("operation failed", slog.Any("error", err))

// Output:
// {
//   "level": "ERROR",
//   "msg": "operation failed",
//   "error": {
//     "msg": "failed to get user: connection failed (internal)",
//     "code": "internal",
//     "cause": "connection failed",
//     "attrs": {
//       "user_id": "123"
//     }
//   }
// }
```

### Stack Trace Configuration

```go
// Enable stack traces in development
apperr.Configure(
    apperr.WithStacktrace(true),
)

// Disable stack traces in production (default)
apperr.Configure(
    apperr.WithStacktrace(false),
)

// Check current setting
if apperr.IsStacktraceEnabled() {
    // Stack traces are being captured
}
```

### Connect-RPC Integration

Both packages take a logger with this method, so one implementation serves v1 and v2:

```go
// slogLogger adapts *slog.Logger to the Logger interface of apperr/connect and apperr/connectv2.
type slogLogger struct {
    *slog.Logger
}

func (l *slogLogger) Error(ctx context.Context, msg string, err error, attrs ...slog.Attr) {
    args := make([]any, 0, len(attrs)+1)
    args = append(args, slog.Any("error", err))
    for _, attr := range attrs {
        args = append(args, attr)
    }
    l.ErrorContext(ctx, msg, args...)
}

logger := &slogLogger{Logger: slog.New(slog.NewJSONHandler(os.Stdout, nil))}
```

#### connect-go v1 (`connectrpc.com/connect`)

```go
import (
    "connectrpc.com/connect"

    apperrconnect "github.com/pannpers/go-apperr/apperr/connect"
)

// The v1 interceptor covers unary RPCs.
path, handler := userv1connect.NewUserServiceHandler(svc,
    connect.WithInterceptors(apperrconnect.NewErrorHandlingInterceptor(logger)),
)
```

#### connect-go v2 (`connectrpc.com/connect/v2`)

```go
import (
    "connectrpc.com/connect/v2"

    "github.com/pannpers/go-apperr/apperr/connectv2"
)

// The v2 interceptor is a connect.ServerInterceptor, so it covers unary and streaming RPCs.
server := connect.NewServer(
    connectv2.NewErrorHandlingInterceptor(logger),
)
```

Both packages send clients the same code and message for the same error:

| Error returned by the handler | Code sent to the client | Message sent to the client | Logged |
| --- | --- | --- | --- |
| any error wrapping `context.Canceled`, while the request context is canceled | `Canceled` | empty | No |
| `AppErr` with a client code | the AppErr's code | `AppErr.Error()`, e.g. `invalid input (invalid_argument)` | No |
| `AppErr` with a server code | the AppErr's code | `internal server error` | Yes |
| `*connect.Error` | unchanged | unchanged | If its code is a server error |
| any other error | `Unknown` | `internal server error` | Yes |

A canceled request means the client gave up on the call (it closed the tab or lost the network), so it is
not logged as a server error. The first row applies only while the request context itself is canceled: a
`context.Canceled` from a context the server canceled on its own, while the client still waits, falls
through to the other rows and is logged. `context.DeadlineExceeded` has no such row, because a deadline
can be the server's own timeout.

In v2, the original error is attached with `(*connect.Error).WithCause`, so `errors.Is` and `errors.As`
still find it in server-side code (for example, another interceptor). The cause is never sent to clients.

You can migrate one service at a time: v1 handlers keep using `apperr/connect` while v2 handlers use
`apperr/connectv2`.

## Error Codes

go-apperr provides comprehensive status code support compatible with gRPC and Connect-RPC:

### Server Errors (5xx)

- `Internal` - Internal server error
- `Unknown` - Unknown error
- `DataLoss` - Unrecoverable data loss
- `Unimplemented` - Operation not implemented
- `Unavailable` - Service temporarily unavailable
- `DeadlineExceeded` - Operation timed out

### Client Errors (4xx)

- `InvalidArgument` - Invalid request parameters
- `NotFound` - Resource not found
- `AlreadyExists` - Resource already exists
- `PermissionDenied` - Insufficient permissions
- `Unauthenticated` - Invalid or missing authentication
- `FailedPrecondition` - Operation precondition failed
- `Aborted` - Operation aborted
- `OutOfRange` - Operation out of valid range
- `ResourceExhausted` - Resources exhausted
- `Canceled` - Operation canceled

## API Reference

### Core Functions

- `apperr.New(code, msg, attrs...)` - Create new error
- `apperr.Wrap(err, code, msg, attrs...)` - Wrap existing error
- `apperr.WithReason(reason)` - Attribute that gives an error a machine-readable reason
- `apperr.Configure(opts...)` - Configure global settings
- `apperr.IsStacktraceEnabled()` - Check stack trace setting

### Error Methods

- `AppErr.Error()` - Implement error interface
- `AppErr.Unwrap()` - Support for error unwrapping
- `AppErr.Is(target)` - Support for error comparison
- `AppErr.LogValue()` - Implement slog.LogValuer

### Code Methods

- `Code.IsServerError()` - Check if code represents server error
- `Code.ToConnect()` - Convert to a connect-go v1 code
- `connectv2.ToConnectCode(code)` - Convert to a connect-go v2 code
- `Code.String()` - String representation

## Configuration

### Stack Trace Options

```go
// Enable/disable stack traces
apperr.Configure(apperr.WithStacktrace(true))

// Check current setting
enabled := apperr.IsStacktraceEnabled()
```

## Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by [testify](https://github.com/stretchr/testify) for its clean API design
- Built for compatibility with [Connect-RPC](https://connectrpc.com/) and gRPC
- Uses Go's standard `log/slog` for structured logging

## Support

- 📖 [Documentation](https://godoc.org/github.com/pannpers/go-apperr)
- 🐛 [Issues](https://github.com/pannpers/go-apperr/issues)
- 💬 [Discussions](https://github.com/pannpers/go-apperr/discussions)
